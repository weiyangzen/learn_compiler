# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_icm_pool.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_icm_pool.c`
- Purpose: allocates and recycles SW ICM memory for STEs, modify actions, and modify-header patterns using device memory, MKEYs, buddy allocators, and a “hot memory” delayed-free model.
- Important symbols/configuration: `mlx5dr_icm_pool_create()/destroy()`, `mlx5dr_icm_alloc_chunk()/free_chunk()`, per-type hot-memory thresholds, `dr_icm_pool_mr_create()` for DM+MKEY setup, `dr_icm_buddy_create()` for backing allocators, and STE cache preallocation for STE ICM.
- Dependencies: device-memory allocation (`mlx5_dm_sw_icm_alloc`), MKEY creation, buddy allocator, domain chunk/hash-table slab caches, steering sync command.
- Integration role: foundational allocator for all compiled steering memory; higher layers consume `mlx5dr_icm_chunk` objects and derive ICM/rkey/MR addresses from them.
- Risks: frees are deferred into `hot_chunks_arr` until sync threshold triggers, so memory pressure and reuse latency are coupled to hardware synchronization; chunk sizing and address calculations differ by ICM type and must stay aligned with hardware entry sizes.
- Study notes: STE chunks additionally carry parallel software caches (`ste_arr`, `hw_ste_arr`, `miss_list`) so the pool is both a device-memory allocator and a host-side state cache.
