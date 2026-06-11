# Research: sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/Kconfig

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/Kconfig`
- Purpose: Kconfig entry enabling the DPAA2 qDMA driver as `CONFIG_FSL_DPAA2_QDMA`.
- Important configuration: `tristate`, `depends on ARM64`, `depends on FSL_MC_BUS && FSL_MC_DPIO`, and `select DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`.
- Dependencies/integration: constrains the driver to NXP DPAA2 MC bus environments with DPIO support; no standalone platform build path is exposed here.
- Study notes: the driver is intended as an MC-bus DMA engine, not a generic MMIO DMA block.
