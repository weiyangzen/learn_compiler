# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-plane.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-plane.c`
- Purpose: implements DCSS DRM plane validation and programming, including format/modifier checks, rotation limits, scaler setup, DPR base addresses, DTG placement, and channel enable/disable.
- Important symbols/config: `dcss_common_formats`; primary-vs-overlay modifier tables; `dcss_plane_atomic_check()` enforces size/rotation/cropping/modifier rules; `dcss_plane_atomic_update()` programs DPR, scaler, DTG, and alpha.
- Dependencies: DRM atomic helpers, framebuffer DMA helpers, `dcss_dpr_*`, `dcss_scaler_*`, and `dcss_dtg_*`.
- Integration role: this is the per-plane hardware programming layer for DCSS. It translates DRM plane state into memory layout, scaler configuration, rotation, destination position, and DTG channel state.
- Risks: base-address math is format-specific and easy to break for packed YUV; `dcss_plane_needs_setup()` assumes both old/new framebuffers exist before dereferencing format/modifier; overlay planes intentionally force linear-only scanout even when modifiers are present.
- Study note: follow the update order carefully: DPR format/resolution/rotation, address programming, scaler setup, DTG placement/alpha, then channel enables.
