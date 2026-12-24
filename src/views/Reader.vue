<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import { invoke } from "@tauri-apps/api/core";
import { convertFileSrc } from "@tauri-apps/api/core";

const route = useRoute();
const router = useRouter();
const comicId = route.params.id;

const loading = ref(true);
const error = ref("");
const pages = ref([]); // 页面 URL 列表
const pageCount = ref(0);
const currentPage = ref(0); // 0 起始
const mode = ref("paged"); // paged | scroll
const direction = ref(localStorage.getItem("readDirection") || "ltr"); // ltr | rtl
const spread = ref(localStorage.getItem("pageSpread") || "single"); // single | double
const showToolbar = ref(true);

// ---------- 双页间距 ----------
const spreadGapPct = ref(Number(localStorage.getItem("spreadGap") || 0));
const pagedRef = ref(null);
const containerW = ref(0);
const containerH = ref(0);
const pageAspects = ref({}); // 页码 -> 宽高比

watch(spreadGapPct, (v) => localStorage.setItem("spreadGap", String(v)));

function onImgLoad(index, e) {
  const img = e.target;
  if (img.naturalHeight) {
    pageAspects.value[index] = img.naturalWidth / img.naturalHeight;
  }
}

function measureContainer() {
  const el = pagedRef.value;
  if (!el) return;
  containerW.value = el.clientWidth;
  containerH.value = el.clientHeight;
}

function pageUrl(index) {
  return convertFileSrc(pages.value[index], "img");
}

// ---------- 初始化 ----------
onMounted(async () => {
  try {
    const paths = await invoke("get_comic_pages", { id: comicId });
    pages.value = paths;
    pageCount.value = paths.length;
    const progress = await invoke("get_progress", { id: comicId });
    if (progress) {
      currentPage.value = Math.min(progress.page, pageCount.value - 1);
      mode.value = progress.mode === "scroll" ? "scroll" : "paged";
    }
  } catch (e) {
    error.value = String(e);
  } finally {
    loading.value = false;
  }
  window.addEventListener("keydown", onKey);
  window.addEventListener("resize", measureContainer);
  nextTick(measureContainer);
});

onBeforeUnmount(() => {
  window.removeEventListener("keydown", onKey);
  window.removeEventListener("resize", measureContainer);
  flushProgress();
});

// ---------- 进度保存（节流） ----------
let saveTimer = null;
watch([currentPage, mode], () => scheduleSave());

function scheduleSave() {
  clearTimeout(saveTimer);
  saveTimer = setTimeout(flushProgress, 400);
}

function flushProgress() {
  clearTimeout(saveTimer);
  if (!pageCount.value) return;
  invoke("save_progress", {
    id: comicId,
    page: currentPage.value,
    mode: mode.value,
  }).catch(() => {});
}

// ---------- 翻页模式 ----------
const pageStep = computed(() => (spread.value === "double" ? 2 : 1));

function nextPage() {
  currentPage.value = Math.min(currentPage.value + pageStep.value, pageCount.value - 1);
}

function prevPage() {
  currentPage.value = Math.max(currentPage.value - pageStep.value, 0);
}

// 当前要显示的页码列表（DOM 顺序；rtl 时当前页在右、下一页在左）
const spreadPages = computed(() => {
  if (mode.value !== "paged" || spread.value === "single") {
    return [currentPage.value];
  }
  const next = currentPage.value + 1;
  const hasNext = next < pageCount.value;
  if (direction.value === "rtl") {
    return hasNext ? [next, currentPage.value] : [currentPage.value];
  }
  return hasNext ? [currentPage.value, next] : [currentPage.value];
});

// 双页布局：高度撑满容器，宽度按图片宽高比计算
const pageLayouts = computed(() => {
  const idxs = spreadPages.value;
  const H = containerH.value;
  const W = containerW.value;
  if (!H || !W) return idxs.map((i) => ({ i, width: null }));
  let ws = idxs.map((i) => {
    const a = pageAspects.value[i];
    return a ? H * a : H * 0.7; // 图片未加载完时的近似值
  });
  const sum = ws.reduce((s, w) => s + w, 0);
  if (sum > W) {
    const s = W / sum;
    ws = ws.map((w) => w * s);
  }
  return idxs.map((i, k) => ({ i, width: Math.floor(ws[k]) }));
});

// 最大间距：两页之外的剩余空间（滑到最大时两页贴齐两边）
const maxGap = computed(() => {
  if (pageLayouts.value.length < 2 || !containerW.value) return 0;
  const sum = pageLayouts.value.reduce((s, p) => s + (p.width || 0), 0);
  return Math.max(0, containerW.value - sum);
});

const spreadGapPx = computed(() => Math.round((maxGap.value * spreadGapPct.value) / 100));

const pageInfoText = computed(() => {
  if (
    mode.value === "paged" &&
    spread.value === "double" &&
    currentPage.value + 1 < pageCount.value
  ) {
    return `${currentPage.value + 1}-${currentPage.value + 2} / ${pageCount.value}`;
  }
  return `${currentPage.value + 1} / ${pageCount.value}`;
});

function toggleSpread() {
  spread.value = spread.value === "single" ? "double" : "single";
  localStorage.setItem("pageSpread", spread.value);
}

// 日漫（rtl）时「下一页」在左边
function goForward() {
  direction.value === "rtl" ? prevPage() : nextPage();
}

function goBackward() {
  direction.value === "rtl" ? nextPage() : prevPage();
}

function onKey(e) {
  if (mode.value !== "paged") {
    return;
  }
  if (e.key === "ArrowRight") goForward();
  else if (e.key === "ArrowLeft") goBackward();
  else if (e.key === "Escape") back();
}

function onPageClick(e) {
  if (mode.value !== "paged") return;
  const x = e.clientX / window.innerWidth;
  if (x < 0.3) goBackward();
  else if (x > 0.7) goForward();
  else showToolbar.value = !showToolbar.value;
}

// ---------- 条漫模式：跟踪当前页 ----------
let observer = null;

function onScrollContainer(el) {
  if (!el || mode.value !== "scroll") return;
  observer?.disconnect();
  observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          const idx = Number(entry.target.dataset.index);
          if (!Number.isNaN(idx)) currentPage.value = idx;
          break;
        }
      }
    },
    { root: el, threshold: 0.1 }
  );
  el.querySelectorAll("[data-index]").forEach((img) => observer.observe(img));
  // 跳转到上次进度
  const target = el.querySelector(`[data-index="${currentPage.value}"]`);
  target?.scrollIntoView();
}

watch(mode, async (m) => {
  if (m !== "scroll") {
    observer?.disconnect();
    observer = null;
    return;
  }
  await new Promise((r) => setTimeout(r, 50));
  const el = document.querySelector(".scroll-container");
  if (el) onScrollContainer(el);
});

// 模式/双页/工具条变化后重新测量容器尺寸
watch([mode, spread, showToolbar], () => nextTick(measureContainer));

function toggleDirection() {
  direction.value = direction.value === "ltr" ? "rtl" : "ltr";
  localStorage.setItem("readDirection", direction.value);
}

function back() {
  flushProgress();
  router.push("/");
}
</script>

<template>
  <div class="reader" @click="onPageClick">
    <div v-if="loading" class="center hint">加载中…</div>
    <div v-else-if="error" class="center error">{{ error }} <button @click.stop="back()">返回</button></div>

    <template v-else>
      <!-- 工具条（占位不遮挡漫画） -->
      <div v-if="showToolbar" class="toolbar" @click.stop>
        <button @click="back()">← 返回</button>
        <span class="page-info">{{ pageInfoText }}</span>
        <div class="spacer" />
        <button v-if="mode === 'paged'" @click="toggleSpread()">
          {{ spread === "double" ? "双页模式" : "单页模式" }}
        </button>
        <div v-if="mode === 'paged' && spread === 'double'" class="gap-slider">
          <span>间距</span>
          <input type="range" min="0" max="100" v-model.number="spreadGapPct" />
        </div>
        <button v-if="mode === 'paged'" @click="toggleDirection()">
          {{ direction === "rtl" ? "日漫模式（右→左）" : "普通模式（左→右）" }}
        </button>
        <button @click="mode = mode === 'paged' ? 'scroll' : 'paged'">
          {{ mode === "paged" ? "切换条漫" : "切换翻页" }}
        </button>
      </div>

      <!-- 翻页模式 -->
      <div
        v-if="mode === 'paged'"
        class="paged"
        ref="pagedRef"
        :style="{ gap: spreadGapPx + 'px' }"
      >
        <div v-for="p in pageLayouts" :key="p.i" class="page-slot">
          <img
            :src="pageUrl(p.i)"
            :style="p.width ? { width: p.width + 'px' } : {}"
            alt="page"
            draggable="false"
            @load="onImgLoad(p.i, $event)"
          />
        </div>
      </div>

      <!-- 条漫模式 -->
      <div v-else class="scroll-container" :ref="onScrollContainer">
        <img
          v-for="(p, i) in pages"
          :key="p"
          :data-index="i"
          :src="convertFileSrc(p, 'img')"
          loading="lazy"
          alt="page"
          draggable="false"
        />
      </div>
    </template>
  </div>
</template>

<style scoped>
.reader {
  height: 100%;
  background: #101013;
  position: relative;
  user-select: none;
  display: flex;
  flex-direction: column;
}

.center {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 12px;
  align-items: center;
  justify-content: center;
}

.hint {
  color: #888;
}

.error {
  color: #ff7a7a;
}

.toolbar {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  background: rgba(20, 20, 24, 0.95);
}

.spacer {
  flex: 1;
}

.page-info {
  color: #aaa;
  font-variant-numeric: tabular-nums;
}

.paged {
  flex: 1;
  min-height: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.page-slot {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.page-slot img {
  max-height: 100%;
  object-fit: contain;
}

.gap-slider {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #aaa;
  font-size: 0.9em;
  white-space: nowrap;
}

.gap-slider input[type="range"] {
  width: 120px;
  accent-color: #6a6a8a;
}

.scroll-container {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.scroll-container img {
  width: 100%;
  max-width: 900px;
  display: block;
}
</style>
