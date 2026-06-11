# Research: sources/bpf-next/include/linux/dma-fence-chain.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-fence-chain.h`
Purpose: container fence representing a timeline/linked chain of fences.

Important symbols: `struct dma_fence_chain`, `to_dma_fence_chain()`, `dma_fence_chain_contained()`, specialized allocator macro `dma_fence_chain_alloc()`, `dma_fence_chain_free()`, iterator macro `dma_fence_chain_for_each`, and helpers `dma_fence_chain_walk()`, `dma_fence_chain_find_seqno()`, `dma_fence_chain_init()`. Dependencies are the base fence API, RCU, `irq_work`, and slab allocation.

Integration role: lets code represent ordered fence history while keeping sequence numbers and previous links. Risks: ownership is subtle because an allocated-but-uninitialized chain must be freed with `dma_fence_chain_free()`, but initialized/published chains must use refcounted `dma_fence_put()`; also `prev` is RCU-protected.

Study notes: unlike arrays, chains preserve ordering semantics and are intended for timeline traversal.
