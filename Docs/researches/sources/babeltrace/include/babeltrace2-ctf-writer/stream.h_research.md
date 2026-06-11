# Research: sources/babeltrace/include/babeltrace2-ctf-writer/stream.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/stream.h`
Purpose: legacy runtime API for streams and packet flushing. Important symbols: discarded-event counters, `bt_ctf_stream_append_event()`, packet header/context getters/setters, `bt_ctf_stream_flush()`, `bt_ctf_stream_create()`, and accessors for class/name/id with compatibility refcount wrappers. Dependencies: `<stdint.h>` and opaque `bt_ctf_event`, `bt_ctf_field`, `bt_ctf_stream_class`. Integration role: owns packet assembly and event emission for the CTF writer path. Risks/study notes: comments encode semantic preconditions that are not type-checked, such as matching packet header/context types and not mutating events after append.
