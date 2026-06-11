# Research: sources/bpf-next/mm/shrinker_debug.c

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/shrinker_debug.c`
- Purpose: debugfs frontend for shrinkers, exposing object counts and a manual scan trigger.
- Important symbols: `shrinker_debugfs_count_show()`, `shrinker_debugfs_scan_write()`, `shrinker_debugfs_add()`, `shrinker_debugfs_rename()`, `shrinker_debugfs_detach()/remove()`, and late init `shrinker_debugfs_init()`.
- Dependencies and integration: uses `shrinker_mutex` and `shrinker_list` from the shrinker core, plus memcg iteration and debugfs helpers. Each registered shrinker gets `count` and `scan` files under `/sys/kernel/debug/shrinker/...`.
- Risks: manual `scan` writes invoke arbitrary shrinker `scan_objects()` callbacks with caller-supplied memcg ID, node, and scan count; the file validates input but otherwise trusts shrinker implementations. Count enumeration can be interrupted by signals during memcg iteration.
- Study notes: `count` aggregates `count_objects()` per node and memcg; `scan` is imperative and non-seekable. Naming is managed separately so shrinkers can be renamed without re-registering.
