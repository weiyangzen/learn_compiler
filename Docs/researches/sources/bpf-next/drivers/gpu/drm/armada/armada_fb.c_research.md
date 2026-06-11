# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_fb.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_fb.c`
Armada framebuffer creation and DRM fourcc→hardware-format translation. `armada_framebuffer_create()` maps DRM pixel formats to Armada `fmt/mod` register values, builds a `drm_framebuffer`, and pins one GEM object; `armada_fb_create()` validates plane-handle usage, maps imported buffers if needed, and rejects scanout objects without a usable device address. Risks/study notes: multi-plane support is limited to all planes sharing one handle, hardware format coverage is explicit and finite, and scanout requires imported buffers to collapse to a single mapped region.
