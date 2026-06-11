# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_dma_rmgr.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_dma_rmgr.c`
- Bitmap-based allocator for ISYS DMA channels per DMA engine.
- `ia_css_isys_dma_channel_rmgr_acquire/release` use `N_ISYS2401_DMA_CHANNEL_PROCS[dma_id]` to constrain capacity and mark channels active in `isys_dma_rsrc`.
- Risk note: both init/uninit call `memset(&isys_dma_rsrc, 0, sizeof(isys_dma_rsrc_t))`, which clears only one element of the array rather than the whole table; that is a visible correctness bug if multiple DMA IDs exist.
