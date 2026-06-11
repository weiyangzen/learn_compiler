# Research: sources/babeltrace/src/lib/graph/message/event.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/message/event.c`
Purpose: implements `BT_MESSAGE_TYPE_EVENT` creation, pooling, recycling, and accessors around `struct bt_message_event`. Key symbols are `create_event()`, `create_event_message()`, the four exported `bt_message_event_create*()` variants, `bt_message_event_recycle()`, and borrow helpers for `event` and default clock snapshot. Dependencies: event/packet/stream/stream-class/clock-snapshot internals, graph-owned message pools, object pool APIs, and heavy precondition macros; integration role is to turn trace IR `bt_event_class` + stream/packet state into graph messages while freezing packet/stream/event-class once embedded. Risks/study notes: correctness depends on strict stream-class compatibility, default clock class vs `with_cs` invariants, and recycling only fully initialized messages; study alongside `bt_event_recycle()`, graph pool setup, and stream/packet freeze semantics.
