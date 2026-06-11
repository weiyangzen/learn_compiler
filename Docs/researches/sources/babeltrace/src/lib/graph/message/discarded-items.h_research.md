# Research: sources/babeltrace/src/lib/graph/message/discarded-items.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/message/discarded-items.h`
Defines the concrete `bt_message_discarded_items` payload: base message, owned stream ref, beginning/end default clock snapshots, and `bt_property_uint count`. This is the private layout used by message accessors and by iterator auto-seek when it rewrites discarded-range metadata. Study note: both discarded-events and discarded-packets share the same storage shape, with message type distinguishing semantics.
