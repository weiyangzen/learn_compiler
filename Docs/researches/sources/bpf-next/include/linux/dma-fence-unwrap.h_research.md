# Research: sources/bpf-next/include/linux/dma-fence-unwrap.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-fence-unwrap.h`
Purpose: deep-iterator support for recursively unwrapping fence containers (chains and arrays) into flat fence iteration/merge operations.

Important symbols: `struct dma_fence_unwrap`, `dma_fence_unwrap_first()/next()`, iterator macro `dma_fence_unwrap_for_each`, `__dma_fence_unwrap_merge()`, `dma_fence_dedup_array()`, and convenience macro `dma_fence_unwrap_merge(...)`. Dependencies are the fence container types, though the header only forward-declares `struct dma_fence`.

Integration role: code that wants every underlying fence rather than container nodes can use this without manual type branching. Risk is mostly algorithmic: callers merging many containers allocate cursor arrays on the stack via the macro.

Study notes: this is a utility layer that complements `dma_fence_array_for_each` and `dma_fence_chain_for_each`.
