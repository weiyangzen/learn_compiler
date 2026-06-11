# Research: sources/babeltrace/src/lib/graph/message/stream.h

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/message/stream.h`
Purpose: defines `struct bt_message_stream` and the enum-to-string helper for default clock snapshot state. Important symbols are the stored `stream`, `default_cs`, and `default_cs_state` fields. Integration role: shared private layout for stream message accessors and log formatting; risk is that state and pointer must remain synchronized.
