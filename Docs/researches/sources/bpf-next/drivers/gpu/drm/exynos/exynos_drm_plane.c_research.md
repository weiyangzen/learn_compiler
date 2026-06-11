# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_plane.c

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_plane.c`
- Purpose: common Exynos DRM plane implementation that translates DRM atomic plane state into Exynos-local clipped/scaled coordinates, validates format/modifier/capability use, and hooks plane updates into CRTC-specific callbacks.
- Important symbols: `exynos_plane_get_size()` clips visible width/height; `exynos_plane_mode_set()` computes fixed-point `h_ratio`/`v_ratio`, clipped `src`/`crtc` rectangles in `exynos_drm_plane_state`; `exynos_drm_plane_check_format()` gates `DRM_FORMAT_MOD_SAMSUNG_64_32_TILE`; `exynos_drm_plane_check_size()` enforces no-scaling or 2x rules from plane capabilities.
- DRM integration: installs `drm_plane_funcs` and `drm_plane_helper_funcs`; `atomic_check` prepares Exynos state, `atomic_update`/`atomic_disable` dispatch to `exynos_crtc->ops`; `exynos_plane_init()` exposes zpos, blend mode, and alpha properties from `exynos_drm_plane_config`.
- Dependencies: DRM atomic/framebuffer/blend helpers plus local `exynos_drm_crtc`, framebuffer DMA/GEM support, and the Exynos plane config/state types.
- Risks/study notes: `exynos_plane_mode_set()` divides by `crtc_w`/`crtc_h` with no local zero check, so it relies on DRM core validation; modifier support is intentionally narrow; update logic assumes the CRTC backend consumes the already-clipped internal state, not raw DRM coordinates.
