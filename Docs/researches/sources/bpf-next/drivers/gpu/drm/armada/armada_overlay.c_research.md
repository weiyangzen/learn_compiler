# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_overlay.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_overlay.c`
- Purpose: implements the DRM overlay plane for Armada, including atomic state handling, property plumbing, and register programming for YUV/RGB video overlays.
- Important symbols: `struct armada_overlay_state`, atomic hooks `armada_drm_overlay_plane_atomic_update/disable`, legacy update shim `armada_overlay_plane_update`, property handlers `armada_overlay_set_property/get_property`, supported formats in `armada_ovl_formats`, and color-key property creation.
- Dependencies/integration: builds on `armada_plane_state` from `armada_plane.h`, MMIO definitions from `armada_hw.h`, DRM atomic helpers, and Armada-specific helpers like `armada_reg_queue_*`, `drm_fb_to_armada_fb()`, `drm_to_armada_crtc()`.
- Risks: register writes are heavily conditional on old/new state diffs; missed conditions can cause stale hardware state. Color-key state is split across three component registers plus `DMA_CTRL1` and optionally `ADV_REG`, so property-to-hardware mapping is easy to regress.
- Study notes: `armada_csc()` forces full-range RGB output even for limited-range YUV input because overlay output is blended with full-range graphics. Packed YUV odd-pixel source offsets toggle `CFG_SWAPUV`, an important hardware quirk.
