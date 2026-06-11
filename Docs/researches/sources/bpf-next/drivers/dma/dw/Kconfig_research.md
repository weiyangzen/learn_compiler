# Research: sources/bpf-next/drivers/dma/dw/Kconfig

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/Kconfig`
- Kconfig for the older DesignWare AHB DMAC family and related wrappers: hidden `DW_DMAC_CORE`, user-visible platform `DW_DMAC`, PCI `DW_DMAC_PCI`, and Renesas `RZN1_DMAMUX`.
- `DW_DMAC_CORE` selects `DMA_ENGINE`; the platform/PCI front-ends both select the core.
- Study note: unlike the eDMA subtree, this family supports both platform and PCI enumeration and also serves as a dependency for a front-end DMAMUX driver.
