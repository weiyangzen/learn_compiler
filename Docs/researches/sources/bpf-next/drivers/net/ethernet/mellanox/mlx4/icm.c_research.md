# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/icm.c

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/icm.c`
- Purpose: Internal Context Memory allocator and table manager for mlx4 firmware-owned object spaces.
- Important symbols/configuration: `MLX4_ICM_ALLOC_SIZE`, `MLX4_TABLE_CHUNK_SIZE`; `mlx4_alloc_icm`/`free_icm`; `mlx4_MAP_ICM`, `UNMAP_ICM`, `MAP_ICM_AUX`; `mlx4_table_get`/`put`/`find`; `mlx4_init_icm_table`/`cleanup_icm_table`.
- Dependencies: page allocator, scatterlist/DMA mapping APIs, mlx4 firmware map/unmap commands via `fw.c`, and data structures from `icm.h`.
- Integration role: Provides the backing memory and lazy chunk mapping for firmware tables such as QP/CQ/EQ/MTT-like regions. It is part allocator, part virtual-memory manager for device-visible ICM space.
- Risks: High-order allocation fallback logic is performance-sensitive and can fail under memory pressure. Non-coherent chunks depend on `dma_map_sg` and chunk-local `nsg` accounting. `mlx4_table_find()` intentionally only supports lowmem mappings; it returns `NULL` for highmem-backed tables. Refcounts are simple integers protected by a mutex, so all users must respect that locking model.
- Study notes: The key pattern is “allocate/mmap one 256 KB table chunk on first use, increment refcount per object range, unmap/free when refcount drops to zero.” Reserved firmware objects are pinned by incrementing the initial chunk refcount during table init.
