# Research: sources/bpf-next/include/linux/idr.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/idr.h`
- Purpose: full in-kernel IDR/IDA allocation API for mapping small integer IDs to pointers (`idr`) or just allocating IDs (`ida`).
- Important symbols/config: `struct idr`, `struct ida`, init macros (`IDR_INIT`, `DEFINE_IDR`, `IDA_INIT`, `DEFINE_IDA`), lock wrappers, allocation/removal/find iteration APIs, cyclic cursor helpers, cleanup-class helper `idr_alloc`, and `idr_for_each_*` traversal macros.
- Dependencies: built on radix tree / xarray internals, GFP allocation flags, per-CPU preload state, RCU rules, and cleanup helpers.
- Integration role: foundational generic allocator used across subsystems needing sparse integer namespaces without fixed-size tables.
- Risks: synchronization rules are easy to misuse: lockless `idr_find()` requires RCU and independent object lifetime management; preload sections must be ended with `idr_preload_end()`; callers must free IDs on error paths.
- Study notes: understand the distinction between `idr` (ID->pointer map) and `ida` (ID allocator only); `IDR_RT_MARKER` and `IDR_FREE` show how free-space tracking piggybacks on radix-tree tags.
