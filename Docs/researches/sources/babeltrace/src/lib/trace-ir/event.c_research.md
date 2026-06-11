# Research: sources/babeltrace/src/lib/trace-ir/event.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/event.c`
- Builds and tears down runtime event objects. `bt_event_new()` allocates an event and materializes fields from stream/event class field-class definitions for common context, specific context, and payload.
- `_bt_event_set_is_frozen()` recursively freezes/unfreezes child fields and propagates to the packet; destroy/borrow helpers expose class/stream/packet/field accessors.
- Dependencies are field creation/reset, packet, stream, and event-class internals. Integration is with pooled allocation from `event_class->event_pool` declared elsewhere.
- Risk/study note: runtime event correctness depends on class-attached field classes already being frozen and scope-marked; this file assumes those invariants rather than revalidating them.
