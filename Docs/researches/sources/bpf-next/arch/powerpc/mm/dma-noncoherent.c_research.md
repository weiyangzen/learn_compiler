# Research: sources/bpf-next/arch/powerpc/mm/dma-noncoherent.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/dma-noncoherent.c`
- Purpose: cache maintenance for non-coherent DMA on PowerPC.
- Important symbols/config: `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_dma_prep_coherent()`, with internal `__dma_sync()` and highmem page-segment walker.
- Dependencies/integration: built on cache flush/invalidate primitives and `page_address`/`kmap_atomic` access. Exported arch hooks back DMA API semantics (`DMA_TO_DEVICE`, `DMA_FROM_DEVICE`, etc.).
- Risks: alignment-sensitive invalidation for `DMA_FROM_DEVICE` avoids dropping unrelated dirty cachelines; that branch is correctness-critical. Highmem segmented walking must preserve IRQ state.
- Study notes: small file, but semantics are subtle: “from device” is the dangerous case because invalidate is only safe on cacheline boundaries.
