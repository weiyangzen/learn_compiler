# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_prime.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_prime.c`
- Purpose: dma-buf export/import support, including virtio-specific UUID exposure and imported-buffer reification as guest blob resources when supported.
- Important symbols: `virtgpu_dmabuf_ops`, `virtio_gpu_resource_assign_uuid()`, `virtgpu_gem_prime_export()`, `virtgpu_dma_buf_import_sgt()`, `virtgpu_gem_prime_import()`.
- Dependencies/integration: exports use `virtio_dma_buf_export`; imports attach to foreign dma-bufs, pin/map SG tables, and create guest blob resources backed by imported memory.
- Risks/study notes: cross-device blob export requires UUID support and correct blob flags. Import path reuses `buf->resv` directly and depends on attachment move notifications to detach/unmap safely.
