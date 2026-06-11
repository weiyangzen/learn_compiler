# Research: sources/bpf-next/drivers/dma/dw-edma/Kconfig

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/Kconfig`
- Introduces `DW_EDMA` and `DW_EDMA_PCIE` Kconfig entries for Synopsys DesignWare eDMA support, gated by `PCI && PCI_MSI`.
- `DW_EDMA` selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; `DW_EDMA_PCIE` is a glue layer on top of the core.
- Study note: the dependency on PCI/MSI is important because this subtree is not a generic platform-only eDMA implementation in the visible code; the PCIe front-end is the expected deployment path here.
