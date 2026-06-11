# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_display.c

Source group: `group-001323-0134e17218b1`
Grouped report: `Docs/researches/groups/group-001323-0134e17218b1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_display.c`
- Purpose: common display-side helper code for hotplug handling, page flips, framebuffer creation/validation, modifier conversion, display properties, scanout position queries, suspend/resume helpers, and panic scanout access.
- Important symbols/config: `amdgpu_display_hotplug_work_func`; flip path `amdgpu_display_crtc_page_flip_target`, `amdgpu_display_flip_work_func`, `amdgpu_display_unpin_work_func`; framebuffer path `amdgpu_display_user_framebuffer_create`, `amdgpu_display_framebuffer_init`, `convert_tiling_flags_to_modifier[_gfx12]`, `amdgpu_display_verify_sizes`; display property builders in `amdgpu_display_modeset_create_props`; scanout helpers `amdgpu_display_get_crtc_scanoutpos` and `amdgpu_crtc_get_scanout_position`; panic helpers `amdgpu_display_get_scanout_buffer` and `amdgpu_display_set_pixel`.
- Dependencies: DRM core/helpers (`fb`, `modeset`, `vblank`, `edid`, atomic dirtyfb), TTM/BO helpers, AMDGPU display function table in `adev->mode_info.funcs`, tiling/modifier macros, runtime PM, I2C/DDC, and panic infrastructure.
- Integration role: this is the generic glue between AMDGPU BO/tiling state and DRM KMS expectations. It translates BO metadata into framebuffer modifiers, schedules safe flip execution around fences/vblank, and exposes device-agnostic helpers reused by ASIC-specific display backends.
- Risks: flip handling has multiple asynchronous states (`PENDING`/`SUBMITTED`) protected by `event_lock`; mistakes here are race-prone. Modifier conversion is dense and architecture-sensitive; wrong tiling/DCC interpretation can make imported or userspace-created scanout buffers invalid. `panic_abo` is a global static, so panic rendering assumes serialized panic access as documented. Imported dma-bufs are only accepted when scanout placement constraints allow it.
- Study notes: the critical path is `fb_create` -> BO tiling/modifier normalization -> size verification. For display timing, read `amdgpu_display_get_crtc_scanoutpos()` with its “fudged vblank start” logic; it explains how IRQ timing and scanout position diverge.
