# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_plane.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_plane.c`
- Purpose: plane implementation for primary and cursor scanout, including damage-based flushes, imported-buffer handling, panic path support, and scanout updates.
- Important symbols: `virtio_gpu_translate_format()`, plane state duplication, `virtio_gpu_primary_plane_update()`, `virtio_gpu_cursor_plane_update()`, `virtio_gpu_plane_prepare_fb()/cleanup_fb()`, panic helpers, and `virtio_gpu_plane_init()`.
- Dependencies/integration: updates dumb buffers via transfer-to-host commands, then flushes host resources; modeset requests from CRTC are consumed here via `output->needs_modeset`; imported dma-bufs are dynamically attached and mapped into guest resources.
- Risks/study notes: fencing behavior differs for dumb, guest blob, and imported buffers. `virtio_gpu_resource_flush()` may wait briefly on a fence after notify, so latency/debugging should focus there when display updates stall.
