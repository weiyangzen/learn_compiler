# Research: sources/babeltrace/src/lib/trace-ir/event-class.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/event-class.h`
- Internal layout for `struct bt_event_class`: specific-context/payload structure field classes, owned user-attributes map, namespace/name/uid, numeric ID, log-level property, EMF URI, event object pool, and `frozen`.
- `bt_event_class_freeze` is dev-only unless `BT_DEV_MODE` is enabled; `bt_event_class_borrow_stream_class_inline()` derives ownership via the parent object link.
- Integration role: this header binds event classes to streams, field classes, and pooled event allocation.
- Study note: the inline parent borrow makes the parent object relationship part of the ABI contract for many helpers in `event-class.c` and `event.c`.
