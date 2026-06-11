# Research: sources/bpf-next/include/linux/shrinker.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/shrinker.h`
- Purpose: VM reclaim callback interface for slab/non-slab shrinkers, including memcg-aware deferred work tracking.
- Important symbols: `struct shrink_control`, `struct shrinker`, `struct shrinker_info(_unit)`, return sentinels `SHRINK_STOP`/`SHRINK_EMPTY`, flags `SHRINKER_NUMA_AWARE`, `SHRINKER_MEMCG_AWARE`, `SHRINKER_NONSLAB`, and lifecycle helpers `shrinker_alloc()`, `shrinker_register()`, `shrinker_free()`.
- Dependencies/configuration: uses refcount/completion/RCU; memcg and debug support extend the struct under `CONFIG_MEMCG` and `CONFIG_SHRINKER_DEBUG`.
- Integration role: cache-owning subsystems register a shrinker with `count_objects` and `scan_objects` so global or memcg reclaim can apply pressure.
- Risks: semantics distinguish “cannot determine/skip” (`0`), “empty” (`SHRINK_EMPTY`), and “deadlock blocked” (`SHRINK_STOP`); getting those wrong harms reclaim efficiency or causes reclaim loops.
- Study notes: the header documents an asynchronous refcounted teardown model, not simple unregister-and-free.
