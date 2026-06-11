# Research: sources/bpf-next/drivers/media/common/videobuf2/videobuf2-dma-contig.c

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/videobuf2-dma-contig.c`
Purpose: `vb2_mem_ops` backend for physically/DMA-contiguous buffers, with MMAP, USERPTR, DMABUF import, and DMABUF export support.

Important symbols/configuration:
- `struct vb2_dc_buf` stores device, DMA address, optional vaddr, sg tables, frame vector, DMA-BUF attachment, and cache-coherency state.
- Allocation splits into `vb2_dc_alloc_coherent` vs `vb2_dc_alloc_non_coherent`, keyed by `vb->vb2_queue->non_coherent_mem`.
- Cache maintenance is in `vb2_dc_prepare`/`vb2_dc_finish`, and respects core-set skip flags.
- `vb2_dma_contig_set_max_seg_size()` is an integration helper for devices that need large merged DMA segments.

Dependencies/integration:
- Built on Linux DMA API, `sg_table`, `frame_vector`, and DMA-BUF attachment/export APIs.
- Exported as `vb2_dma_contig_memops` for queues that want contiguous DMA memory.

Risks:
- `vaddr` may legitimately be unavailable for coherent buffers with `DMA_ATTR_NO_KERNEL_MAPPING`, or if vmap fails.
- USERPTR and imported DMABUF paths require the mapped DMA view to be contiguous enough; short contiguous spans are rejected.
- Non-coherent paths depend on explicit syncs and queue cache-hint policy being correct.

Study notes:
- Compare three ownership models: core-owned MMAP allocation, pinned USERPTR, and imported DMABUF attachment.
- Export path duplicates SG state per attachment rather than reusing one mapped scatterlist.
