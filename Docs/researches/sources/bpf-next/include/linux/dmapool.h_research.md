# Research: sources/bpf-next/include/linux/dmapool.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dmapool.h`
Declares the DMA pool API for small coherent allocations: create/destroy pools, allocate/free blocks, and managed (`dmam_`) variants. Main symbols are `dma_pool_create_node()`, `dma_pool_alloc()`, `dma_pool_zalloc()`, and `dmam_pool_create()`, with `CONFIG_HAS_DMA` stubs when DMA support is absent. Dependencies are NUMA/scatterlist/IO headers and `struct device`; integration role is shared memory management for drivers that need many fixed-size DMA-safe objects. Risk/study note: callers must handle the no-DMA stub case and respect alignment/boundary constraints supplied at pool creation.
