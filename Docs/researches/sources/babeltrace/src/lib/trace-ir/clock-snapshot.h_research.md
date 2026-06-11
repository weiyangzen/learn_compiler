# Research: sources/babeltrace/src/lib/trace-ir/clock-snapshot.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/clock-snapshot.h`
- Declares internal `struct bt_clock_snapshot`: object header, owning clock class, raw cycle value, cached nanoseconds-from-origin, overflow flag, and `is_set`.
- Inline helpers are the main behavior surface: `bt_clock_snapshot_set()`, `bt_clock_snapshot_reset()`, `set_ns_from_origin()`, and `bt_clock_snapshot_set_raw_value()`.
- Dependencies are `clock-class.h` plus `utils.h`, specifically `bt_util_ns_from_origin_clock_class()` for cached conversion.
- Risk/study note: `set_ns_from_origin()` only sets `ns_from_origin_overflows = true` on failure and never clears it on success; combined with recycle/reset only clearing `is_set`, pooled snapshots can retain a stale overflow flag across reuse.
