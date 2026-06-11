# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_counters.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_counters.c`
- Purpose: implements flow counter allocation, pooling, periodic bulk polling, cached query APIs, and local wrapper objects for already-acquired counters.
- Important symbols: `struct mlx5_fc_stats` owns the xarray of aging counters, workqueue, bulk-query buffer, and `mlx5_fs_pool`. `mlx5_fc_create/destroy/query` are the main public APIs. `mlx5_fc_local_create/get/put` manage refcounted local-only counter descriptors.
- Dependencies: firmware command helpers from `fs_cmd.h`, generic pooling from `fs_pool.h`, device state from `mlx5_core.h`, and xarray/workqueue/kernel allocators.
- Integration role: aging counters are inserted into an xarray and asynchronously refreshed by `mlx5_fc_stats_work`; query callers can read raw cached totals or delta-since-last-read values. Pool-backed counters reduce FW allocation overhead when `flow_counter_bulk_alloc` is supported.
- Concurrency model: the big synchronization note matters. Bulk polling iterates the xarray under `xas_lock`, drops it around HW bulk queries, and uses `lastuse` timestamps to avoid updating counters created after a query started.
- Risks: `mlx5_fc_query_cached()` mutates `lastbytes/lastpackets`, so it is stateful and not a pure read. Pool/free paths distinguish `SINGLE`, `POOL_ACQUIRED`, and `LOCAL`; wrong type handling leaks FW counters or double-frees local wrappers. Bulk-buffer growth is one-way and allocation failure is tolerated with degraded behavior.
- Study notes: follow the three layers separately: single-counter FW allocation, pool bulk allocation/release, and periodic stats refresh. The code is structured so bulk pools optimize allocation, while bulk query optimizes readback.
