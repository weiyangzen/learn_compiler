# Research: sources/bpf-next/arch/microblaze/mm/consistent.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/mm/consistent.c`
Implements `arch_dma_prep_coherent(struct page *page, size_t size)`. It converts the page to a physical address with `page_to_phys()` and flushes D-cache lines across `[paddr, paddr + size)`.

Dependencies are DMA map ops and `flush_dcache_range()`. Integration role is MicroBlaze’s architecture hook for preparing coherent DMA memory. Risk/study point: this operates on physical addresses, so correctness depends on MicroBlaze cache flush semantics matching physical addressing.
