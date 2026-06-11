# Research: sources/binutils-gdb/sim/bfin/dv-bfin_dma.h

Source group: `group-000595-f25bb8eb84f5`
Grouped report: `Docs/researches/groups/group-000595-f25bb8eb84f5_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_dma.h`
Purpose: register bit definitions for DMA channel configuration, IRQ status, and peripheral-map fields.

Important symbols/configuration: `DMAEN`, `WNR`, `WDSIZE_*`, `DMA2D`, `DI_EN`, `NDSIZE_*`, `DMAFLOW_*`, `DMA_DONE`, `DMA_ERR`, `DMA_RUN`, `CTYPE`.

Dependencies/integration: consumed by the DMA channel model and likely DMAC glue.

Risks/study notes: these constants effectively define the device ABI for descriptor interpretation and interrupt status behavior.
