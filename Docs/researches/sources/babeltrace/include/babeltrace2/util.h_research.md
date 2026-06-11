# Research: sources/babeltrace/include/babeltrace2/util.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/util.h`
- Purpose: Small utility API, currently exposing clock-cycle to nanoseconds conversion.
- Important symbols/configuration: Status enum `bt_util_clock_cycles_to_ns_from_origin_status`; function `bt_util_clock_cycles_to_ns_from_origin(cycles, frequency, offset_seconds, offset_cycles, ns_from_origin)`.
- Dependencies: Includes `<stdint.h>`; relies on generic function-status constants defined elsewhere.
- Integration role: Standalone helper for code that needs timestamp normalization without going through a clock-class object.
- Risks: Preconditions are strict: nonzero/non-`UINT64_C(-1)` frequency, `offset_cycles < frequency`, output pointer non-null. Overflow is surfaced explicitly and must be handled; negative final timestamps are valid.
- Study notes: The documentation spells out the exact arithmetic sequence. This is useful for auditing conversions elsewhere because it defines the canonical semantics for cycle/offset handling.
