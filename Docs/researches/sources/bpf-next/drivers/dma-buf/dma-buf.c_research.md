# Research: sources/bpf-next/drivers/dma-buf/dma-buf.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-buf.c`
- Purpose: implements the main DMA-BUF object model: anon-file creation, global tracking, attach/detach, mapping, CPU access, poll/ioctl behavior, vmap, debugfs, and sync-file import/export.
- Key symbols/config: global `dmabuf_list`, `dma_buf_export()`, `dma_buf_fd/get/put()`, attach/map/unmap helpers, `dma_buf_ioctl()`, `dma_buf_poll()`, SG wrapping helpers, `dma_buf_invalidate_mappings()`, `dma_buf_begin/end_cpu_access()`, `dma_buf_vmap/vunmap()`.
- Dependencies/integration: integrates VFS, pseudo-fs mount `dmabuf`, `dma_resv`, `dma_fence`, `sync_file`, importer/exporter callback tables, debugfs, and tracepoints.
- Risks/study notes: lock discipline is explicit and critical; many APIs require the reservation lock held while others must be called unlocked. `CONFIG_DMABUF_DEBUG` wraps SG tables to hide `struct page`. Notable visible mismatch: the `dma_buf_set_name()` comment mentions `-EBUSY` when attached, but the implementation simply replaces the name under spinlock. Another visible oddity is attachment waits: static importers wait on `DMA_RESV_USAGE_KERNEL` inside `dma_buf_map_attachment()`, while dynamic importers are expected to synchronize externally.
