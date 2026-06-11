# Research: sources/bpf-next/include/linux/pch_dma.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pch_dma.h`
Purpose: platform DMA-engine slave descriptor for Intel PCH DMA. Important symbols are `enum pch_dma_width` and `struct pch_dma_slave` (`dma_dev`, channel ID, register addresses, width). Dependency is `dmaengine.h`; integration role is board/driver configuration for DMA clients targeting this controller. Study note: this is a narrow controller-specific descriptor, not a generic DMA slave config replacement.
