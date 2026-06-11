# Research: sources/bpf-next/arch/sh/drivers/dma/dma-pvr2.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/dma-pvr2.c`
Purpose: DMA backend for Dreamcast PowerVR2, layered on top of a cascaded SH DMAC channel. Key symbols: `pvr2_dma_interrupt()`, `pvr2_request_dma()`, `pvr2_xfer_dma()`, `xfer_complete`, `PVR2_CASCADE_CHAN`. Dependencies/integration: requests the PVR2 IRQ and separately reserves the cascade SH DMAC channel. Risks/study notes: residue reporting is just a boolean completion flag, not a byte count; init logs IRQ registration failure but still proceeds to request the cascade channel and register the DMAC.
