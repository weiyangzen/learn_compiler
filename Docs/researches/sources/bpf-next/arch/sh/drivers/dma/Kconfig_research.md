# Research: sources/bpf-next/arch/sh/drivers/dma/Kconfig

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/Kconfig`
Purpose: configuration for legacy SH DMA stack plus Dreamcast/SH7760 adjunct DMA units. Key config: `SH_DMA`, `SH_DMA_IRQ_MULTI`, `SH_DMA_API`, `NR_ONCHIP_DMA_CHANNELS`, `SH_DMABRG`, `PVR2_DMA`, `G2_DMA`. Integration role: shapes IRQ mapping logic, channel counts, and which DMA backends/sysfs/API pieces are compiled. Study notes: `SH_DMA_API` explicitly conflicts conceptually with dmaengine use.
