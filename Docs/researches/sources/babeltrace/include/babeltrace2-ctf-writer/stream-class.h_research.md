# Research: sources/babeltrace/include/babeltrace2-ctf-writer/stream-class.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/stream-class.h`
Purpose: legacy API for stream class schema/configuration. Important symbols: constructor `bt_ctf_stream_class_create()`, name/id accessors, packet/event header/context type setters/getters, event-class enumeration and registration, clock assignment, and compatibility `get/put()` wrappers. Dependencies: `object.h` plus opaque types for trace, event class, field type, and clock. Integration role: stream classes bind event classes and timing to a trace-level schema. Risks/study notes: clock association is stream-class scoped in this API, so timing semantics are not purely trace-global.
