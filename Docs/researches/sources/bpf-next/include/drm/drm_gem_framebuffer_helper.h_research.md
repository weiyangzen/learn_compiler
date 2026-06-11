# Research: sources/bpf-next/include/drm/drm_gem_framebuffer_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_gem_framebuffer_helper.h`
Provides GEM-to-framebuffer bridge helpers: get backing object per plane, destroy/create-handle callbacks, framebuffer init/create helpers, vmap/vunmap and CPU-access wrappers, AFBC detection, and AFBC framebuffer initialization. It depends on dma-buf, `iosys_map`, framebuffer/GEM/format types, and mode command structs. Integration role is to reduce boilerplate for GEM-backed framebuffer creation and access. Risks are AFBC modifier handling and ensuring per-plane object/layout data in `drm_mode_fb_cmd2` matches the selected `drm_format_info`.
