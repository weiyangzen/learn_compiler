# Research: sources/bpf-next/include/linux/dma-fence-array.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-fence-array.h`
Purpose: container fence type that aggregates multiple fences and signals based on them.

Important symbols: `struct dma_fence_array_cb`, `struct dma_fence_array`, `to_dma_fence_array()`, iterator macro `dma_fence_array_for_each`, allocation/init/create helpers, `dma_fence_match_context()`, and traversal helpers `dma_fence_array_first()/next()`. Dependencies include the base fence API and `irq_work`.

Integration role: drivers or sync code can bundle several fences into one object without flattening them manually. Risks: `callbacks[]` is a counted flexible array sized by `num_fences`, and code must distinguish between arrays and plain fences when iterating.

Study notes: this is one of the fence container forms referenced by `dma-fence.h` and unwrapped by `dma-fence-unwrap.h`.
