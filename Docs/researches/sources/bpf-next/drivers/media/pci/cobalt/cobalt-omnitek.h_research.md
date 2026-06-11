# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-omnitek.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-omnitek.h`
- Purpose: DMA descriptor format and helper prototypes.
- Important symbols: `struct sg_dma_descriptor`, all descriptor/DMA function declarations.
- Dependencies: `scatterlist`, `struct cobalt`, `struct cobalt_stream`.
- Integration role: contract between V4L2 buffer code and DMA engine support.
- Study notes: descriptor fields are raw hardware layout, not abstracted.
