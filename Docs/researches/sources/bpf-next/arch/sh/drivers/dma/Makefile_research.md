# Research: sources/bpf-next/arch/sh/drivers/dma/Makefile

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/Makefile`
Purpose: DMA driver object selection. Key config: `dma-sh.o dma-api.o dma-sysfs.o` under `CONFIG_SH_DMA_API`, plus optional `dma-pvr2.o`, `dma-g2.o`, `dmabrg.o`. Integration role: ties the legacy DMA API to backend implementations.
