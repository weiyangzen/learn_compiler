# Research: sources/bpf-next/drivers/block/null_blk/zoned.c

Source group: `group-001067-01978c2285fa`
Grouped report: `Docs/researches/groups/group-001067-01978c2285fa_research.md`

## `sources/bpf-next/drivers/block/null_blk/zoned.c`
- Purpose: implements zoned-device behavior for `null_blk`, including zone layout creation, zone reporting, write/append rules, zone management ops, and configfs-driven fault/state injection.
- Important symbols: `null_init_zoned_dev()` validates `zone_size`/`zone_capacity`, allocates `dev->zones`, initializes conventional vs sequential zones, and programs `queue_limits` (`BLK_FEAT_ZONED`, `chunk_sectors`, append/open/active limits). `null_process_zoned_cmd()` is the main dispatch for zoned I/O and management ops. `null_zone_write()` enforces write-pointer semantics and zone-append behavior.
- Dependencies/configuration: relies on `null_blk.h` types/helpers plus block-layer zone enums/status codes; uses `trace_nullb_*` tracepoints from `trace.h`; lock type switches between `spinlock` and `mutex` based on `dev->memory_backed`.
- Integration role: this is the zoned backend for the null block driver, translating user-configured geometry/limits into per-zone state and feeding the block layer through report/revalidate callbacks and queue limits.
- Risks: dual-locking model means callers must respect whether zone state is protected by IRQ-safe spinlocks or mutexes; resource counters (`nr_zones_*`) and `zone_res_lock` must stay consistent across state transitions; `NULL_ZONE_INVALID_WP` is used for read-only/offline zones, so write/append paths depend on strict sentinel handling.
- Study notes: follow the state machines around `null_check_zone_resources()`, `null_open_zone()/close_zone()/finish_zone()/reset_zone()`, and `null_set_zone_cond()`; note that `null_report_zones()` copies zone state into a local `blk_zone` specifically to avoid stacked-driver mutation of the backing array.
