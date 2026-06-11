# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.c`
- Purpose: generic pooled allocator for “bulks” of homogeneous resources, using bitmaps and three usage lists (`unused`, `partially_used`, `fully_used`).
- Important symbols: `mlx5_fs_bulk_bitmap_alloc/init/cleanup/get_free_amount`, `mlx5_fs_pool_init/cleanup/acquire_index/release_index`. Internal helpers allocate/free bulks and move list membership as occupancy changes.
- Dependencies: generic kernel bitmap/list/mutex infrastructure plus pool callbacks supplied by resource-specific code such as flow counters.
- Integration role: abstracts reusable bulk allocation logic away from any specific FW object. Resource-specific code only supplies `bulk_create`, `bulk_destroy`, and threshold update policy.
- Concurrency: `pool_lock` protects list movement and unit counters. Acquisition prefers partially-used bulks, then unused bulks, then creates a new bulk.
- Risks: release path can physically destroy a fully freed bulk when `available_units > threshold`; resource-specific thresholds directly affect churn. `mlx5_fs_bulk_release_index()` treats releasing an already-free slot as error. Some comments suggest API mismatch (“would rather return void”), indicating legacy semantics.
- Study notes: understand the list state machine first; almost all behavior is “which list is this bulk in after an acquire/release?”
