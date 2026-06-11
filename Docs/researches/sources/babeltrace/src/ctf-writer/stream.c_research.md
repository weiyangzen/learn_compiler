# Research: sources/babeltrace/src/ctf-writer/stream.c

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/stream.c`
- Purpose: runtime stream implementation: create stream files, hold packet header/context and pending events, auto-populate known fields, derive timestamps from mapped clock fields, serialize packets, and flush them to disk.
- Important symbols: `bt_ctf_stream_common_initialize/finalize`, `bt_ctf_stream_create_with_id()`, `auto_populate_packet_header()`, `auto_populate_packet_context()`, `visit_field_update_clock_value()`, `bt_ctf_stream_append_event()`, `bt_ctf_stream_append_discarded_events()`, and `bt_ctf_stream_flush()`.
- Dependencies and role: depends on stream class, trace, writer, event/field APIs, `ctfser`, and clock mapping from field types. This is the main execution path that turns validated schema + field instances into CTF packet bytes.
- Risks/study notes: `auto_populate_event_header()` appears to gate timestamp auto-fill on `bt_ctf_field_get_type_id(id_field)` instead of `timestamp_field`, which can suppress or mis-handle timestamp population. `set_packet_context_packet_size()` unconditionally sets `packet_size`; unlike `content_size`, it does not tolerate a missing field even though later flush logic has a “no packet_size field” path. Packet flush is two-pass for packet context: serialize once, compute sizes/timestamps, seek back, rewrite packet context, then close the packet.
