# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_display.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_display.c`
- Purpose: KMS scanout implementation for virtio-gpu, creating CRTCs/connectors/encoders/framebuffers and translating display-info/EDID into DRM modes.
- Important symbols: CRTC funcs/helpers, `virtio_gpu_framebuffer_init()`, `vgdev_output_init()`, `virtio_gpu_user_framebuffer_create()`, `virtio_gpu_modeset_init()/fini()`.
- Dependencies/integration: modesets are ultimately emitted through `virtio_gpu_cmd_set_scanout()`, planes come from `virtio_gpu_plane_init()`, and connector mode probing prefers EDID but falls back to display-info or default 1024x768.
- Risks/study notes: preferred-mode validation is loose by design, accepting exact default or near-host-reported size; actual modeset is deferred to plane update, so understanding `output->needs_modeset` is key.
