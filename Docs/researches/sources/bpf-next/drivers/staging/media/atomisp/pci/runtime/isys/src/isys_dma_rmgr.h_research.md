# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_dma_rmgr.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_dma_rmgr.h`
- Private state for the ISYS DMA resource manager.
- `isys_dma_rsrc_t` is minimal: one active bitmap and an active-count.
- Study note: channel identity is entirely external; this file only tracks occupancy.
