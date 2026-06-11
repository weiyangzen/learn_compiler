# Research: sources/bpf-next/mm/shrinker.c

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/shrinker.c`
- Purpose: core shrinker registry and reclaim dispatch, including global and memcg-aware shrinkers, deferred scan accounting, and lifecycle management for dynamically allocated shrinkers.
- Important symbols: global `shrinker_list`/`shrinker_mutex`; memcg-only `shrinker_info`, `shrinker_idr`, `set_shrinker_bit()`, `expand_shrinker_info()`; reclaim engine `do_shrink_slab()` and public `shrink_slab()`; lifecycle APIs `shrinker_alloc()`, `shrinker_register()`, `shrinker_free()`.
- Dependencies and integration: sits between reclaim code and individual shrinkers. Uses RCU, refcounting, tracepoints (`trace_mm_shrink_slab_*`), memcg/node metadata, and debugfs helpers from `shrinker_debug.c`.
- Risks: correctness depends on careful RCU/refcount sequencing so shrinkers are neither missed nor freed while in use. Memcg mode adds another layer: per-node bitmaps, deferred counters, dynamic array expansion, and reparenting on cgroup teardown.
- Study notes: `do_shrink_slab()` is the policy core for deciding scan depth from `count_objects()`, priority, `seeks`, and deferred work. Compare the two dispatch paths: `shrink_slab_memcg()` bitmap walk versus global `list_for_each_entry_rcu()` traversal.
