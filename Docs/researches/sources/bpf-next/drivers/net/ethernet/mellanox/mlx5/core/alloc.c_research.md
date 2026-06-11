# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/alloc.c

Source group: `group-002553-d8f0150e1c13`
Grouped report: `Docs/researches/groups/group-002553-d8f0150e1c13_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/alloc.c`
- Purpose: low-level buffer and doorbell allocation utilities for `mlx5`, with NUMA-aware DMA-coherent allocation and doorbell-page suballocation.
- Important symbols/configuration: `mlx5_dma_zalloc_coherent_node()` temporarily overrides the device NUMA node under `alloc_mutex` to steer `dma_alloc_coherent()`. `mlx5_frag_buf_alloc_node()` allocates a fragmented page list (`mlx5_frag_buf`) and verifies DMA alignment against `page_shift`. `mlx5_db_pgdir` represents a doorbell page plus bitmap; `mlx5_db_alloc_node()` carves doorbells out of existing pages or allocates a new page directory, and `mlx5_db_free()` releases and tears down fully free pages. `mlx5_fill_page_frag_array_perm()` populates PAS entries with optional permission bits.
- Dependencies: uses DMA API, bitmap helpers, page size/cache line sizing, and `mlx5_priv` mutexes/lists.
- Integration role: shared memory-allocation substrate used by queue objects and command/data-path structures that need DMA-visible pages or doorbell records.
- Risks: alignment assumptions are strict; misaligned DMA mappings are treated as fatal allocation failures. Doorbell allocation relies on `cache_line_size()` granularity, so correctness depends on hardware/driver agreement about doorbell slot sizing.
- Study notes: the important distinction is fragmented queue buffers versus doorbell pages. Queue fragments are sized by requested buffer size; doorbells are fixed-size slots inside a coherent page tracked by a bitmap.
