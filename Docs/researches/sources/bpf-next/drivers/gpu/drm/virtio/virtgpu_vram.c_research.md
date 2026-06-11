# Research: sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_vram.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/virtio/virtgpu_vram.c`
- Purpose: GEM/VRAM object support for host-visible virtio-gpu blob resources, including mmap and dma-buf export plumbing.
- Important symbols: `virtio_gpu_vram_free()` asynchronously unmaps/unrefs created resources; `virtio_gpu_vram_mmap()` validates mappable blobs, waits for `map_state`, selects cache attributes from `map_info`, and remaps host-visible PFNs; `virtio_gpu_vram_map()` allocates a `drm_mm` node and issues `virtio_gpu_cmd_map()`.
- Dependencies: DRM GEM object hooks, `drm_mm`, `io_remap_pfn_range`, DMA resource mapping, `virtio_gpu_cmd_*` operations from `virtgpu_vq.c`, and blob flags like `VIRTGPU_BLOB_FLAG_USE_MAPPABLE`.
- Integration role: this file connects blob resource creation to Linux memory mappings. `virtio_gpu_vram_create()` creates the blob resource, reserves host-visible aperture space when needed, and returns a GEM object using `virtio_gpu_vram_funcs`.
- Risks: cleanup is deferred and command-driven, so failures can leave state transitions asynchronous; `virtio_gpu_vram_map_dma_buf()` returns an empty stub `sg_table` for non-mappable virtio consumers, which is subtle but intentional ABI behavior.
- Study notes: the mmap path only works after an async map reply has moved `map_state` out of `STATE_INITIALIZING`; the dma-buf export path distinguishes host-visible mappings from UUID-based access.
