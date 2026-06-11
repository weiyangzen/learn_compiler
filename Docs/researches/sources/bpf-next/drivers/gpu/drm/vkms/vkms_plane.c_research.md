# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_plane.c

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_plane.c`
Purpose: implements VKMS universal plane lifecycle, framebuffer mapping, atomic validation, and per-plane cached frame metadata needed by the compositor.

Important symbols/configuration: `vkms_formats[]` enumerates supported DRM formats, including RGB, YUV, planar/semi-planar formats, high-bit-depth RGB, and small `R1/R2/R4/R8`. State hooks are `vkms_plane_duplicate_state`, `vkms_plane_destroy_state`, `vkms_plane_reset`; atomic helpers are `vkms_plane_atomic_check`, `vkms_plane_atomic_update`, `vkms_prepare_fb`, `vkms_cleanup_fb`; constructor is `vkms_plane_init()`.

Dependencies/integration: builds on DRM shadow-plane helpers (`__drm_gem_*shadow_plane_state`, `drm_gem_fb_vmap/vunmap`, `drm_atomic_helper_check_plane_state`) plus VKMS pixel IO/conversion helpers from `vkms_formats.h` such as `get_pixel_read_line_function()` and `get_conversion_matrix_to_argb_u16()`. If `vkms_config_plane_get_default_pipeline()` is true, it enables color operations through `vkms_initialize_colorops()`.

Risks/study notes: reference ownership is subtle. `atomic_update()` grabs an FB ref into `frame_info`, and `destroy_state()` conditionally drops it only if a CRTC exists and a read refcount is present; this is worth auditing against all state transitions. `vkms_plane_reset()` allocates a fresh `vkms_plane_state` but does not allocate `frame_info`; that implies later code must tolerate a null/late-created `frame_info` or `__drm_gem_reset_shadow_plane()` must provide enough baseline state. Format support breadth means conversion paths, color encoding/range properties, and rotation handling are key follow-up study areas.
