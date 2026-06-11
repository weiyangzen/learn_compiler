# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_dmabuf.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_dmabuf.c`
- Purpose: exports RDMA mmap-backed memory as a `dma_buf` FD object and manages revoke/unmap synchronization.
- Important symbols: `uverbs_dmabuf_ops` implements `attach/map/unmap/release`; `UVERBS_METHOD_DMABUF_ALLOC` resolves a userspace `pgoff` to an `rdma_user_mmap_entry`, asks the driver for PFNs/provider, exports a `dma_buf`, and links it onto `mmap_entry->dmabufs`; `uverbs_dmabuf_fd_destroy_uobj()` revokes mappings, waits for in-flight DMA mappings to drain, and drops the mmap-entry ref.
- Dependencies/config: depends on Linux dma-buf APIs, `dma_resv`, `pci-p2pdma`, and driver ops `pgoff_to_mmap_entry` and `mmap_get_pfns`; imports the `DMA_BUF` namespace.
- Integration role: adds a new FD-based uverbs object for sharing mmap-backed RDMA memory into external dma-buf consumers.
- Risks: this is highly synchronization-sensitive; revoke state, dma-resv locking, kref/completion-based drain, and the release path’s special case for aborted FD allocation all need to stay consistent. Also, `attach` only allows peer-to-peer attachments.
- Study notes: this is one of the newer and more ABI/tooling-relevant pieces in the subset; study alongside mmap/disassociation logic in `uverbs_main.c`.
