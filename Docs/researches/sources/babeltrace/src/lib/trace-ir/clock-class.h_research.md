# Research: sources/babeltrace/src/lib/trace-ir/clock-class.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/clock-class.h`
- Defines internal `struct bt_clock_class`: object header, MIP version, string metadata (`ns`, `name`, `uid`, `description`), frequency/precision/accuracy, epoch/custom-origin settings, UUID, cached `base_offset`, snapshot pool `cs_pool`, and `frozen`.
- Key integration points are `bt_clock_class_freeze`, `bt_clock_class_is_valid`, and inline `bt_clock_class_clock_value_from_ns_from_origin()`, which delegates conversion to `bt_common_clock_value_from_ns_from_origin()` and maps overflow to `BT_FUNC_STATUS_OVERFLOW_ERROR`.
- Dependencies are mostly core runtime pieces: object model, property helpers, UUID/common math, GLib allocation/types, and status codes; this header is the anchor for clock snapshots and stream-class default clock usage.
- Study notes/risk: `base_offset` is explicitly a cached acceleration field used by other APIs, so any setter changing frequency/offset must keep it coherent; the header shows multiple origin modes, including custom origin triplets, which likely affect serialization/ABI behavior.
