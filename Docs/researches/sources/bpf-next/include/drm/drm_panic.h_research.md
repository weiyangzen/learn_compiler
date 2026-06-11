# Research: sources/bpf-next/include/drm/drm_panic.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_panic.h`
Purpose: panic-time scanout/panic-screen support for DRM. Important symbols: `drm_scanout_buffer`, panic lock macros (`drm_panic_trylock`, `drm_panic_lock`, `drm_panic_unlock`) guarded by `CONFIG_DRM_PANIC`, and optional QR generation APIs behind `CONFIG_DRM_PANIC_SCREEN_QR_CODE`. Dependencies: `iosys_map`, `drm_format_info`, `drm_device.mode_config.panic_lock`, page-array fallback mapping. Integration role: defines what driver state is safe to access in panic context and how panic code can write pixels into linear or driver-special buffers; risks are panic-context constraints, lock misuse, and assuming fb-access state that the comments explicitly exclude. Study notes: the long contract comments matter more than the prototypes here.
