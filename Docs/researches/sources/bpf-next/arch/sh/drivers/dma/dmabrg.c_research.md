# Research: sources/bpf-next/arch/sh/drivers/dma/dmabrg.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/dmabrg.c`
Purpose: IRQ demux/registration layer for the SH7760 DMABRG special DMA block. Key symbols: `dmabrg_irq()`, `dmabrg_request_irq()`, `dmabrg_free_irq()`, `dmabrg_handlers`, `DMABRGCR` bit layout. Dependencies/integration: optionally reserves DMAC channel 0, manipulates DMABRG/DMAC registers directly, and exposes a small callback-based API to other drivers. Risks/study notes: handler dispatch assumes registered callbacks are non-NULL for any enabled source; no locking is used by design for audio latency.
