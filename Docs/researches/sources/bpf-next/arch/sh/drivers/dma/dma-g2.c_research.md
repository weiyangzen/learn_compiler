# Research: sources/bpf-next/arch/sh/drivers/dma/dma-g2.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/dma-g2.c`
Purpose: Dreamcast G2 bus DMA backend plugged into the SH DMA API. Key symbols: hardware descriptor structs, `g2_dma_interrupt()`, `g2_xfer_dma()`, `g2_get_residue()`, `g2_dma_info`. Dependencies/integration: uses Dreamcast `HW_EVENT_G2_DMA`, `G2_NR_DMA_CHANNELS`, cache flush helpers, and `register_dmac()`. Risks/study notes: requires 32-byte alignment for source/destination and silently rounds transfer size up; destination address is rebased into G2 window and mode is inverted before programming hardware.
