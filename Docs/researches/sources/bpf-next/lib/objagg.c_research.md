# Research: sources/bpf-next/lib/objagg.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/objagg.c`
Purpose: object aggregation library that deduplicates or nests user-defined objects under “root” objects with optional delta representations.
Important symbols: `struct objagg` owns object hash/list state, root ID allocator, and optional hints; `struct objagg_obj` stores parent/root/delta private pointers, stats, refcount, and inline object bytes; public API centers on `objagg_create/destroy`, `objagg_obj_get/put`, `objagg_stats_get/put`, `objagg_hints_get/put`, and `objagg_hints_stats_get`; aggregation logic flows through user ops `root_create/root_destroy/delta_check/delta_create/delta_destroy`.
Dependencies: `rhashtable`, `ida`, linked lists, sort, tracepoints (`trace/events/objagg.h`), and `linux/objagg.h` types/enums.
Integration role: generic library for subsystems that can compress many similar logical objects into fewer programmed roots plus deltas, with optional offline hint generation for future instances.
Risks: all locking is external; current model only supports roots plus one-level deltas, not arbitrary nesting; hint use can silently fall back if parent assignment fails; root ID allocation semantics depend on hints and `ida_alloc_range()`.
Study notes: read `objagg_obj_init()` for the main decision tree, then `objagg_opt_simple_greedy_fillup_hints()` for optimization strategy; stats distinguish total users from `delta_user_count`, which drives sorting and hint selection.
