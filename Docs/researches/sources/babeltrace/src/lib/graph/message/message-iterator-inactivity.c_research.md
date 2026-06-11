# Research: sources/babeltrace/src/lib/graph/message/message-iterator-inactivity.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/message/message-iterator-inactivity.c`
Purpose: implements a standalone message type carrying a clock snapshot that marks iterator inactivity. Important symbols are `bt_message_message_iterator_inactivity_create()`, the private destroy function, and `bt_message_message_iterator_inactivity_borrow_clock_snapshot_const()`. Dependencies: generic message init, clock snapshot creation/recycling, and assertion macros; integration role is unlike pooled event/packet messages because it is directly heap-allocated and not graph-owned. Risks/study notes: caller must pass a valid clock class and handle ordinary refcount destruction instead of pool recycle; this is a good contrast case for message types with simpler lifetime rules.
