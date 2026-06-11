# Research: sources/bpf-next/arch/m68k/kernel/dma.c

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/kernel/dma.c`
Purpose: m68k DMA cache-maintenance helpers. Key symbols: `arch_dma_prep_coherent()`, `pgprot_dmacoherent()` for non-ColdFire, `arch_sync_dma_for_device()`. Integration/risk/study: relies on `cache_push/cache_clear` and CPU cache-mode bits; direction handling is explicit and warns on unsupported enums.
