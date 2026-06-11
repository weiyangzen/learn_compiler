# Research: sources/babeltrace/src/lib/graph/message/stream.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/message/stream.c`
Purpose: implements stream-beginning and stream-end messages with optional default clock snapshots and state tracking (`KNOWN`/`UNKNOWN`). Important symbols are `create_stream_message()`, `bt_message_stream_beginning_create()`, `bt_message_stream_end_create()`, setters for default clock snapshots, and borrow functions returning both snapshot pointer and state. Dependencies: stream/stream-class internals and clock snapshots; integration role differs from event/packet messages because stream messages are heap-allocated, not graph-pooled. Risks/study notes: if a stream class has a default clock class, a snapshot object is preallocated but may remain `UNKNOWN`; consumers must inspect returned state instead of assuming presence means a valid timestamp.
