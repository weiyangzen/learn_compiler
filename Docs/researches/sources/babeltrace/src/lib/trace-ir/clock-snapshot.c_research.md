# Research: sources/babeltrace/src/lib/trace-ir/clock-snapshot.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/clock-snapshot.c`
- Implements snapshot lifecycle: heap creation (`bt_clock_snapshot_new`), pooled creation (`bt_clock_snapshot_create`), destruction, recycling, and public getters for raw cycles, nanoseconds-from-origin, and borrowed clock class.
- Integration is tightly coupled to `bt_clock_class`: new/create both retain the class; `bt_clock_snapshot_new()` freezes the class; pooled reuse comes from `clock_class->cs_pool`.
- The recycle path is carefully ordered to avoid use-after-free: reset snapshot state first, move the class ref aside, null the embedded class pointer, recycle into the pool, then drop the class ref.
- Risk/study note: `bt_clock_snapshot_get_ns_from_origin()` trusts `ns_from_origin_overflows`; correctness depends on reset/set helpers in the header fully reinitializing overflow state on reuse.
