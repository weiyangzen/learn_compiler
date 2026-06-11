# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_range_manager.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_range_manager.c`
- Purpose: generic TTM range-backed resource manager built on `drm_mm`; owns allocation/free/debug hooks for a memory type.
- Key symbols: `struct ttm_range_manager` wraps `ttm_resource_manager`, `drm_mm`, and a spinlock. `ttm_range_man_alloc/free/intersects/compatible/debug` implement `ttm_resource_manager_func`.
- Dependencies/integration: uses `ttm_resource_init/fini`, `ttm_resource_manager_init`, `ttm_set_driver_manager`, and `drm_mm_insert_node_in_range/remove_node/print`; installed by `ttm_range_man_init_nocheck()` and removed by `ttm_range_man_fini_nocheck()`.
- Risks: locking is split between manager-local `lock` for `drm_mm` and TTM LRU locking inside resource init/fini; teardown depends on `ttm_resource_manager_evict_all()` fully draining allocations before `drm_mm_takedown()`.
