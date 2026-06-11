# Research: sources/bpf-next/drivers/gpu/drm/drm_crtc.c

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_crtc.c`
- Purpose: core DRM CRTC object management and legacy CRTC UAPI. It initializes/cleans CRTC objects, exposes `GETCRTC`/`SETCRTC`, supports legacy non-atomic modeset refcounting, registers CRTC debugfs hooks, and defines CRTC fence metadata.
- Important symbols/configuration: `drm_crtc_init_with_planes()`, `drmm_crtc_init_with_planes()`, `__drmm_crtc_alloc_with_planes()`, `drm_crtc_cleanup()`, `drm_mode_getcrtc()`, `drm_mode_setcrtc()`, `drm_mode_set_config_internal()`, `drm_crtc_check_viewport()`, `drm_crtc_create_fence()`, `drm_crtc_create_scaling_filter_property()`, `drm_crtc_create_sharpness_strength_property()`, and standard atomic properties attachment (`ACTIVE`, `MODE_ID`, `OUT_FENCE_PTR`, `VRR_ENABLED`).
- Dependencies: DRM mode objects, planes/framebuffers, modeset locks/acquire contexts, DMA fences, debugfs CRC support, driver callbacks in `drm_crtc_funcs`, and legacy vs atomic driver capability checks (`DRIVER_ATOMIC`, `drm_drv_uses_atomic_modeset()`).
- Integration role: this file is the CRTC-side equivalent of `drm_connector.c`: it binds driver CRTC callbacks into the common mode-setting object model and ioctl ABI, and coordinates with primary planes and framebuffers for legacy SETCRTC.
- Risks: legacy and atomic paths coexist in the same code. `drm_mode_setcrtc()` has many validation branches around fb lookup, mode conversion, aspect-ratio filtering, connector lookup, and locking retries. Bugs here would affect the main modeset ioctl path. Cleanup also assumes correct atomic destroy hooks if `crtc->state` exists.
- Study notes: `__drm_mode_set_config_internal()` is specifically about non-atomic refcount choreography for old primary-plane semantics. `drm_crtc_check_viewport()` shows a concrete interaction between CRTC rotation state and framebuffer source-coordinate validation.
