# Research: sources/bpf-next/arch/sparc/include/asm/ebus_dma.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/ebus_dma.h`
Purpose: interface for EBUS DMA engine management. Important symbols: `struct ebus_dma_info`, flags, callback contract, `ebus_dma_*` APIs. Dependencies: `spinlock_t`, DMA addresses, IRQ wiring. Integration role: used by SPARC64 PCI/EBUS devices such as the floppy path shown later. Risks/study notes: callback/event model is opt-in via `EBUS_DMA_FLAG_USE_EBDMA_HANDLER`.
