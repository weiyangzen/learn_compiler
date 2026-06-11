# Research: sources/bpf-next/drivers/gpu/drm/drm_color_mgmt.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_color_mgmt.c`
- Purpose: DRM core color-management helpers for CRTC color properties, legacy gamma-table emulation, user ioctls for legacy gamma ramps, plane color encoding/range properties, and LUT/palette programming helpers.
- Important symbols/configuration: `drm_crtc_enable_color_mgmt()` attaches `DEGAMMA_LUT`, `DEGAMMA_LUT_SIZE`, `CTM`, `GAMMA_LUT`, `GAMMA_LUT_SIZE`; `drm_mode_crtc_set_gamma_size()` allocates the legacy `gamma_store`; `drm_color_ctm_s31_32_to_qm_n()` converts userspace S31.32 sign-magnitude values to signed Qm.n form with clamping.
- Legacy gamma path: `drm_crtc_supports_legacy_gamma()` decides whether the CRTC can expose legacy gamma; `drm_crtc_legacy_gamma_set()` either calls `crtc->funcs->gamma_set` or creates a blob and commits an atomic state updating `gamma_lut` or `degamma_lut`; `drm_mode_gamma_set_ioctl()` and `drm_mode_gamma_get_ioctl()` copy tables to and from userspace.
- Plane/color helpers: `drm_get_color_encoding_name()` and `drm_get_color_range_name()` stringify enums; `drm_plane_create_color_properties()` creates per-plane `COLOR_ENCODING` and `COLOR_RANGE` enum properties after validating bitmasks and defaults.
- LUT/programming helpers: `drm_color_lut_check()` and `drm_color_lut32_check()` validate equal-channel and non-decreasing constraints; `drm_crtc_load_gamma_*`, `drm_crtc_fill_gamma_*`, `drm_crtc_load_palette_8()`, and palette-fill helpers program standard LUT/palette layouts.
- Risks/study notes: legacy gamma support aliases to `GAMMA_LUT` if present, otherwise `DEGAMMA_LUT`; the LUT validators check ordering/channel equality but not hardware-specific precision/length beyond blob shape; `fill_gamma_555()` computes blue with `| (r >> 4)` rather than `| (b >> 4)`, which is an observable asymmetry worth verifying against intended RGB555 expansion.
