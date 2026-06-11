# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_gem.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_gem.c`
- Purpose: GEM object creation/open/close paths and the helper type `virtio_gpu_object_array` used for batched reservation/fence handling.
- Important symbols: `virtio_gpu_mode_dumb_create()`, `virtio_gpu_gem_object_open()/close()`, `virtio_gpu_array_*()` helpers, and `virtio_gpu_array_put_free_work()`.
- Dependencies/integration: object creation delegates to `virtio_gpu_object_create()`; open/close attach/detach resources to virgl contexts; array helpers are reused by submit, transfer, and flush paths for reservation locking and fence injection.
- Risks/study notes: dumb buffers are forced to 32 bpp and page-aligned. Array cleanup is delayed via workqueue in some paths, so ownership transfer must be followed carefully.
