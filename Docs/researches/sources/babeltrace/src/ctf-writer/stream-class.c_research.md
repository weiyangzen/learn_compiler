# Research: sources/babeltrace/src/ctf-writer/stream-class.c

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/stream-class.c`
- Purpose: manages stream-class lifetime, default schema initialization, event-class membership, validation against trace/schema rules, clock-class consistency, and metadata serialization.
- Important symbols: `bt_ctf_stream_class_common_initialize/finalize/freeze`, `bt_ctf_stream_class_common_add_event_class()`, `init_event_header()`, `init_packet_context()`, `bt_ctf_stream_class_map_clock_class()`, `bt_ctf_stream_class_serialize()`, and the public create/get/set wrappers.
- Dependencies and role: depends on event-class/event/trace/clock/field-type validation, visitor support, writer helpers, and metadata serialization. This is the schema-level owner of stream defaults before stream instances exist.
- Risks/study notes: automatic event-ID assignment looks inconsistent: after setting the event class ID to `next_event_id`, the code increments `next_event_id` and then stores `*event_id = stream_class->next_event_id`, so the hash-table key may be off by one from the actual assigned ID. Clock mapping may replace specific integer field types with copied/mapped versions, so preexisting external refs to the old field type will not see the mapping change.
