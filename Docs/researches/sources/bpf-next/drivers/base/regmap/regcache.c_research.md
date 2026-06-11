# Research: sources/bpf-next/drivers/base/regmap/regcache.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/regcache.c`
- Purpose: common regcache framework glue: backend selection, default loading, sync/drop policies, cache-only/bypass state, and value-format helpers.
- Important symbols: backend table `cache_types[]`; init/exit `regcache_init()/exit()`; default materialization `regcache_hw_init()`; accessors `regcache_read()/write()`; sync machinery `regcache_sync()`, `regcache_sync_region()`, `regcache_sync_block()`, `regcache_sync_val()`, default single/raw block sync helpers; cache policy toggles `regcache_cache_only()`, `regcache_cache_bypass()`, `regcache_mark_dirty()`, `regcache_reg_cached()`; default lookup/sort helpers.
- Dependencies: backend ops from `internal.h`, public regmap core functions like `regmap_raw_read()`, `_regmap_write()`, `_regmap_raw_write()`, trace hooks in `trace.h`.
- Integration role: canonical implementation used regardless of backend; decides when to build defaults from static config vs hardware, how to skip defaults on resume, and how patches are applied before sync.
- Risks: many paths temporarily flip `cache_bypass`; incorrect driver defaults or readable/volatile tables can poison cache population; `regcache_get_val()`/`set_val()` only handle cache word sizes 1/2/4 unless format callbacks are provided.
- Study notes: if `num_reg_defaults_raw` is supplied without explicit defaults, the core derives cacheable registers by filtering readable and nonvolatile addresses; sync replays `map->patch` before general cache flush.
