# Research: sources/bpf-next/drivers/tee/tee_heap.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/tee_heap.c`
- Purpose: integrates TEE-protected memory pools with DMA-BUF heaps and also provides a static protected-memory pool implementation.
- Important symbols: `struct tee_dma_heap`, `tee_dma_heap_alloc()`, `tee_device_register_dma_heap()`, `tee_device_put_all_dma_heaps()`, `tee_heap_update_from_dma_buf()`, `tee_protmem_static_pool_alloc()`, `protmem_pool_ops_static`.
- Dependencies/integration: conditional on `CONFIG_TEE_DMABUF_HEAPS`; sits between generic DMA-heap/DMA-BUF APIs and TEE protected-memory pool ops (`alloc/free/update_shm/destroy_pool`); used by `tee_shm_register_fd()` to turn DMA-BUF-backed memory into `tee_shm`.
- Risks/study notes: lifetime is shared across `tee_device`, heap registration, DMA-BUF exports, and per-buffer attachments, so the `kref`/mutex/shutdown logic is central; heap names are ABI-like strings (`protected,secure-video`, etc.); static pools assume page-aligned, valid PFNs and translate pool offsets directly into physical addresses.
