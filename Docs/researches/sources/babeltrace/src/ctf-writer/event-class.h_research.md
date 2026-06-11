# Research: sources/babeltrace/src/ctf-writer/event-class.h

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/event-class.h`
Purpose: defines `bt_ctf_event_class_common` and a large set of inline common getters/setters used by the writer.

Important symbols/configuration:
- Fields: `context_field_type`, `payload_field_type`, `frozen`, `valid`, `name`, `id`, `log_level`, `emf_uri`.
- `valid` comment is important: valid implies frozen, but frozen does not imply valid.
- Inline setters enforce ID/log-level/EMF/context/payload invariants, manage refs, and emit logs.
- `bt_ctf_event_class_common_borrow_stream_class()` derives ownership via parent object.

Dependencies/integration:
- Integrates with field-type subsystem, stream class parentage, and logging/assert infrastructure.
- Used by both event-class implementation and event creation/validation flow.

Risks:
- `bt_ctf_event_class_common_set_payload_field_type()` lacks the `frozen` check present in `set_context_field_type()`, an obvious API asymmetry.
- `bt_ctf_event_class_common_borrow_payload_field_type()` does not log/guard null the way context borrow does; callers must handle absent payload carefully.

Study notes:
- The header contains much of the actual policy, not just declarations.
- Parent-based ownership of stream class is central to how event classes are attached into the trace model.
