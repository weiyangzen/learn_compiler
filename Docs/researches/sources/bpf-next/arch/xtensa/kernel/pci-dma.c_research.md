# Research: sources/bpf-next/arch/xtensa/kernel/pci-dma.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/pci-dma.c`
Purpose: DMA cache-maintenance helpers and uncached mapping conversion. Key symbols: `do_cache_op`, `arch_sync_dma_for_cpu/device`, `arch_dma_prep_coherent`, `arch_dma_set_uncached`. Dependencies: cache flush/invalidate ops, highmem handling, MMU-only bypass alias conversion. Integration role: generic DMA API relies on these arch callbacks. Risks/study notes: noMMU coherent behavior is delegated to platform code; highmem paths iterate page-by-page.
