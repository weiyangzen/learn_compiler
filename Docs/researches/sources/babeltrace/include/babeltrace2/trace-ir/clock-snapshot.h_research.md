# Research: sources/babeltrace/include/babeltrace2/trace-ir/clock-snapshot.h

Source group: `group-000004-289344b2018c`
Grouped report: `Docs/researches/groups/group-000004-289344b2018c_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/clock-snapshot.h`

Purpose: public trace-IR data API for reading a message-owned snapshot of a stream clock’s cycle value and converting it to nanoseconds using its clock class.

Important symbols/configuration:
- Opaque type: `bt_clock_snapshot`.
- `bt_clock_snapshot_borrow_clock_class_const()` links the snapshot back to its defining `bt_clock_class`.
- `bt_clock_snapshot_get_value()` returns raw cycle count (`uint64_t`).
- `bt_clock_snapshot_get_ns_from_origin()` performs overflow-checked conversion to signed nanoseconds from origin, with `bt_clock_snapshot_get_ns_from_origin_status`.

Dependencies:
- Depends on `types.h` and, conceptually, on the clock-class API for semantics of frequency/offset/origin.

Integration role:
- This is the read-side counterpart to message creation APIs that accept default clock snapshot values.
- Consumers of event/packet/stream messages use this API to interpret timestamps without owning mutable clock state.

Risks:
- Snapshot lifetime is tied to its owning message; it is a unique object, not independently reference-counted.
- Conversion can overflow, so callers must check status rather than assume all cycle values map cleanly to `int64_t` nanoseconds.
- The API only exposes reading; any expectation of creating or mutating snapshots directly is incorrect.

Study notes:
- Treat a clock snapshot as `(clock_class metadata, raw cycles)` rather than as a standalone timestamp object.
- This file is intentionally minimal because most semantics live in `clock-class.h`.
