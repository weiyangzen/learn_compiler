# Research: sources/babeltrace/src/ctf-writer/stream-class.h

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/stream-class.h`
- Purpose: declares the common stream-class state plus inline accessors and mutators.
- Important symbols: `struct bt_ctf_stream_class_common` with name, event-class collections, IDs, default field types, `frozen`, `valid`, and `clock_class`; inline getters/setters for name/id/event-class access and packet/event context/header field types; writer-side `struct bt_ctf_stream_class`.
- Dependencies and role: depends on object, clock, validation, field types, and visitor types; it is the internal state contract used by `stream-class.c` and stream/event code.
- Risks/study notes: field-type setters enforce structure-only constraints for packet context, event header, and event context. Freezing is a hard mutability boundary checked by most setters. The `clock_class` comment is important: once frozen, the stream class converges toward a single recursively mapped clock class across its own and its event classes’ field types.
