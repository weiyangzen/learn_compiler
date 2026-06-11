# Research: sources/bpf-next/drivers/dma/hsu/Kconfig

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/hsu/Kconfig`
Minimal configuration surface for Intel High Speed UART DMA support. `HSU_DMA` selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; `HSU_DMA_PCI` depends on `HSU_DMA && PCI`. Integration role is purely build gating for the core and PCI front-end. Study note: no prompt/help text is present here, so enablement intent is defined mostly by code and surrounding Kbuild.
