# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_plane.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_plane.c`
Purpose: MediaTek DRM plane state management, especially conversion from generic DRM plane state to MediaTek pending hardware state, plus async cursor update support. Important symbols: `mtk_plane_reset()`, `mtk_plane_update_new_state()`, async check/update hooks, AFBC address derivation, and `mtk_plane_init()`. Dependencies: DRM atomic helpers, DMA GEM helpers, MediaTek CRTC hooks (`mtk_crtc_plane_check`, `mtk_crtc_async_update`, `mtk_crtc_plane_disable`), and AFBC constants from the header. Integration role: bridges generic DRM plane semantics to the MediaTek pipeline’s deferred “pending” programming model. Risks/study notes: AFBC handling assumes header/body layout and block geometry from constants here; async updates are restricted to the cursor plane; pending flags (`dirty`, `async_dirty`) are synchronization points and rely on `wmb()` before CRTC-side consumption.
