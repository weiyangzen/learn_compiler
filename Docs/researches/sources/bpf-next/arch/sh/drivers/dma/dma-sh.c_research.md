# Research: sources/bpf-next/arch/sh/drivers/dma/dma-sh.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/dma-sh.c`
Purpose: main backend for on-chip SH DMACs, including TEI and DMAE error handling. Key symbols: base/IRQ mapping helpers, `calc_xmit_shift()`, `dma_tei()`, `sh_dmac_configure_channel()`, `sh_dmac_xfer_dma()`, `dmaor_reset()`, `dmae_irq_init()`, `sh_dmac_info`. Dependencies/integration: depends on CPU/SoC register headers, optional second DMAC base, and the legacy DMA API. Risks/study notes: channel register addressing skips over shared `DMAOR`; single-address transfers intentionally avoid writing unspecified `SAR/DAR`; init failure after partial DMAE setup has limited unwind paths.
