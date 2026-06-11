# Research: sources/bpf-next/kernel/trace/tracing_map.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/trace/tracing_map.c`
- Purpose: lock-free fixed-capacity hash map specialized for tracing aggregations, with preallocated elements, atomic sum/var fields, and sorted snapshot export.
- Important symbols: `tracing_map_insert()` / `tracing_map_lookup()` share `__tracing_map_insert()`; `tracing_map_add_sum_field()`, `tracing_map_add_var()`, and `tracing_map_add_key_field()` define element layout; `tracing_map_sort_entries()` exports current entries sorted by key or sum.
- Dependencies/config: uses `jhash`, atomics, page-backed `tracing_map_array`, and optional client callbacks via `struct tracing_map_ops`. Capacity is bounded by `TRACING_MAP_BITS_{MIN,MAX}` and field counts from the header.
- Integration role: provides a no-allocation-in-hotpath aggregation primitive for tracers/histograms that need concurrent inserts and later ordered reporting.
- Risks: no deletion or resize, so exhaustion permanently turns inserts into drops until cleared; collisions are managed by linear probing and a duplicated table size, but pathological hash/key behavior can still hurt; correctness depends on memory ordering around publishing `entry->val`.
- Study notes: understand the two-level storage model: hash table entries (`struct tracing_map_entry`) point at a preallocated pool of `struct tracing_map_elt`. Sorting builds temporary `tracing_map_sort_entry` wrappers rather than traversing users directly.
