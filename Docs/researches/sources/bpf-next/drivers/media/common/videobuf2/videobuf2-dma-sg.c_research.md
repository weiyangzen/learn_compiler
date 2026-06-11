# Research: sources/bpf-next/drivers/media/common/videobuf2/videobuf2-dma-sg.c

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/videobuf2-dma-sg.c`
Purpose: `vb2_mem_ops` backend for scatter/gather DMA buffers backed by page allocations or user pages.

Important symbols/configuration:
- `struct vb2_dma_sg_buf` tracks pages, `sg_table`, mapped DMA SG, optional vaddr, DMA-BUF attachment, and `vb`.
- `vb2_dma_sg_alloc_compacted()` tries higher-order page allocations first, then splits pages to reduce fragmentation in the SG list.
- `vb2_dma_sg_prepare`/`vb2_dma_sg_finish` do DMA syncs unless the core told them to skip.
- DMABUF export/import is fully implemented through `vb2_dma_sg_dmabuf_ops` and `vb2_dma_sg_{attach,map,unmap,detach}_dmabuf`.

Dependencies/integration:
- Depends on page allocator, `vm_map_ram`, DMA mapping, frame vectors, SG helpers, and DMA-BUF APIs.
- Exported as `vb2_dma_sg_memops`; this is the non-contiguous DMA alternative to `dma-contig`.

Risks:
- This backend explicitly ignores upper-layer DMA attributes for MMAP allocation.
- `vaddr` mapping uses `vm_map_ram`, so large/high-pressure mappings can fail independently of buffer allocation.
- USERPTR offset handling is manual; callers must respect plane length/offset semantics set by core.

Study notes:
- Unlike `dma-contig`, the cookie returned here is the SG table, not a DMA address.
- DMABUF begin/end CPU access actually perform SG syncs here, unlike the no-op contiguous coherent exporter path.
