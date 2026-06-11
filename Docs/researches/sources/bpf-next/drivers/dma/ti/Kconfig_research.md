# Research: sources/bpf-next/drivers/dma/ti/Kconfig

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/Kconfig`
Declares Kconfig entries for TI DMA-related drivers: `TI_CPPI41`, `TI_EDMA`, `DMA_OMAP`, `TI_K3_UDMA`, `TI_K3_UDMA_GLUE_LAYER`, `TI_K3_PSIL`, and `TI_DMA_CROSSBAR`. Important configuration dependencies include architecture guards (`ARCH_OMAP`, `ARCH_K3`, `ARCH_DAVINCI`, `ARCH_KEYSTONE`), TI SCI dependencies for K3 UDMA, and `DMA_ENGINE` / `DMA_VIRTUAL_CHANNELS` selects. Integration role: controls which DMA subsystems and helper layers build, including auto-selection of PSI-L and crossbar pieces. Risks/study points: whitespace indentation around `help`/`tristate` for some K3 entries is inconsistent, and `TI_K3_PSIL` is hidden/tristate-defaulted off `TI_K3_UDMA`, so build reachability depends on that chain.
