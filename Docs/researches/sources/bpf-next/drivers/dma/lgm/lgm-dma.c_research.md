# Research: sources/bpf-next/drivers/dma/lgm/lgm-dma.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/lgm/lgm-dma.c`
- Purpose: Intel Lightning Mountain DMA driver covering older v22 descriptor-managed mode and newer v3.x controller/channel-managed modes for slave DMA.
- Important symbols/configuration: large register/bitfield map (`DMA_CTRL`, `DMA_CCTRL`, `DMA_PCTRL`, IRQ bits); key objects `ldma_dev`, `ldma_chan`, `ldma_port`, `dw2_desc_sw`; init split `ldma_init_v22` vs v3.x paths; transfer path `ldma_prep_slave_sg`, `ldma_issue_pending`, `dma_interrupt`, `dma_work`.
- Dependencies/integration/risk/study notes: depends on platform resources, resets/clocks, OF DMA translation, and `virt-dma`; integrates instance-specific match data (`dma0`, `dma2tx`, `dma1rx`, etc.) into capability/config behavior; risks include substantial version-dependent branching, mixed interrupt/workqueue completion model, hardware-descriptor vs software-descriptor mode differences, and subtle configuration persistence across client-specific `of_dma` translations.
