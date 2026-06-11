# Research: sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_helper.h

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_helper.h`
Purpose: central public header for sysfb DRM helpers, defining shared device/state structures, helper APIs, and macroized DRM function tables.

- Important symbols: `struct drm_sysfb_device`, `struct drm_sysfb_plane_state`, `struct drm_sysfb_crtc_state`; plane/CRTC/connector/mode-config helper prototypes; convenience macro bundles such as `DRM_SYSFB_PLANE_FUNCS` and `DRM_SYSFB_CRTC_HELPER_FUNCS`.
- Dependencies: DRM core headers, `iosys_map`, `video/pixel_format.h`, optional `screen_info`.
- Integration role: every sysfb frontend uses this header to instantiate a uniform single-plane KMS stack on top of firmware memory.
- Risks/study notes: macros hide substantial behavior; when tracing a driver, expand them mentally into the helper functions implemented in `drm_sysfb_modeset.c`.
