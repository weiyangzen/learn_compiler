# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_fence.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_fence.c`
- Purpose: driver-private GPU fence implementation that tracks virtio completion IDs and signals `dma_fence`s when host responses arrive.
- Important symbols: `virtio_gpu_fence_alloc()`, `virtio_gpu_fence_emit()`, `virtio_gpu_fence_event_process()`, and `virtio_gpu_fence_ops`.
- Dependencies/integration: emitted fences annotate outgoing virtio commands; completion path walks `fence_drv.fences`, signals same-context earlier fences first, and optionally sends DRM events.
- Risks/study notes: `signaled()` always returns false and only warns about pre-emit use, so fences must not escape before `virtio_gpu_fence_emit()`. Matching is by exact `fence_id`, then same-context ordering.
