# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_drv.h

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_drv.h`
- Purpose: central VKMS internal header with shared data structures, helper prototypes, and constants.
- Important symbols: display bounds/constants, `vkms_frame_info`, internal pixel structs, `pixel_read_line_t`/`pixel_write_t`, `conversion_matrix`, `vkms_plane_state`, `vkms_color_lut`, `vkms_crtc_state`, `vkms_output`, and `vkms_device`.
- Dependencies: DRM core/framebuffer/GEM/writeback APIs and Linux hrtimer support.
- Integration role: defines the interfaces between plane format readers, compositor, writeback, config system, and device init.
- Risks: several structs mix ownership/state from multiple subsystems; comments are important for lifetime and precision assumptions, especially `pixel_argb_u16` machine-endian layout and `active_planes` z-order.
- Study notes: this header is the best map of VKMS runtime architecture in this subset.
