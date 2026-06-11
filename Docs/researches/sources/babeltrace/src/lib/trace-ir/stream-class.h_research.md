# Research: sources/babeltrace/src/lib/trace-ir/stream-class.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/stream-class.h`
- Internal layout for `struct bt_stream_class`: owned user attributes and string metadata, numeric ID, multiple support/configuration booleans, packet/event-common structure field classes, default clock class, event-class array, and `frozen`.
- `bt_stream_class_freeze` is dev-only outside `BT_DEV_MODE`; `bt_stream_class_borrow_trace_class_inline()` uses the parent-object relationship to recover the owning trace class.
- Integration role: this header is the schema-level hub for stream-related state consumed by event/packet runtime objects and event-class management.
- Study note: packet/discard/default-clock behavior is encoded as plain booleans here, so invariants are enforced procedurally in `stream-class.c`, not structurally in the type.
