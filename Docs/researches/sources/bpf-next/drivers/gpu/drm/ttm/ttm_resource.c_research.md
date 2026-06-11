# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_resource.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_resource.c`
- Purpose: core TTM resource lifecycle, LRU/bulk-move handling, resource-manager helpers, iterator support, and IO mapping iterators.
- Key symbols: `ttm_resource_init/fini/alloc/free`, `ttm_resource_compatible/intersects`, `ttm_resource_manager_init/evict_all/usage/debug`, LRU cursor APIs, `ttm_lru_bulk_move_*`, `ttm_kmap_iter_*`.
- Dependencies/integration: central glue between `ttm_buffer_object`, resource-manager backends, `dmem_cgroup`, fence eviction tracking, debugfs, and memory mapping helpers (`io_mapping`, `memremap`, `ioremap`, `kmap_local`).
- Risks: many operations require `bdev->lru_lock` or reservation locks; bulk-move cursor invariants are subtle; cgroup charging/uncharging must stay paired across alloc/free failure paths; IO iterator cleanup must match mapping mode.
