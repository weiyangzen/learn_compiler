# Research: sources/bpf-next/fs/mbcache.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/mbcache.c`
- Purpose: generic metadata block cache used for deduplicated key/value entries, primarily by ext2/ext4 extended-attribute code.
- Important symbols/config: `struct mb_cache` owns a fixed-size hash table (`c_hash`), LRU-like list (`c_list`), entry count, shrinker, and background shrink work. Main APIs are `mb_cache_create()`, `mb_cache_destroy()`, `mb_cache_entry_create()`, `mb_cache_entry_find_first/next()`, `mb_cache_entry_get()`, `mb_cache_entry_delete_or_get()`, `mb_cache_entry_touch()`, and `mb_cache_entry_wait_unused()`.
- Dependencies/integration: uses `hlist_bl` bucket locks for hash lookup, a global `mb_entry_cache` slab, VM shrinkers, and workqueues for pressure control. Entries are reusable by key and uniquely identified by key/value pair, which is central to ext* xattr dedup workflows.
- Risks: `c_entry_count` is checked locklessly for shrink scheduling, so it is only heuristic; deletion semantics depend on entry refcount transitions (`2` means hash ref plus caller ref during setup, `1` means only hash/LRU ownership); callers must respect reusable-vs-unique semantics or they can observe confusing duplicates.
- Study notes: `mb_cache_entry_delete_or_get()` is the key race-resolution primitive: delete only if unused, otherwise return a referenced live entry. Shrinker behavior is second-chance style through `MBE_REFERENCED_B`.
