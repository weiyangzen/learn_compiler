# Research: sources/babeltrace/src/ctf-writer/event-class.c

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/event-class.c`
Purpose: implements event-class creation, teardown, freeze/validation helpers, payload/context field-type accessors, field addition, and metadata serialization.

Important symbols/configuration:
- `bt_ctf_event_class_common_initialize()` creates default payload type as a structure, sets `id = -1`, allocates `name` and empty `emf_uri`.
- `bt_ctf_event_class_common_freeze()` freezes the class and its context/payload field types.
- `bt_ctf_event_class_common_validate_single_clock_class()` ensures all recursively mapped clock classes match an expected one.
- Public API wraps common helpers for ID, log level, EMF URI, stream class, payload/context types, and payload field enumeration.
- `bt_ctf_event_class_serialize()` emits CTF `event { ... }` metadata, including `stream_id`, optional `loglevel`, `model.emf.uri`, context, and payload fields.

Dependencies/integration:
- Tied to field-type validation/serialization, stream-class ownership, metadata context, and trace/writer utilities.
- Event instances in [`event.c`](#sourcesbabeltracesrcctf-writereventc) depend on the event class being frozen/validated and attached to a stream class.

Risks:
- `bt_ctf_event_class_set_payload_field_type()` ultimately uses the common inline setter which does not check `frozen`, unlike context-field setter; payload replacement after freeze looks possible from visible code.
- `bt_ctf_event_class_add_field()` validates field name but not explicit recursion/cycle hazards beyond lower-level structure logic.
- `attr_value` in serializer is unused noise, suggesting leftover code and possible maintenance drift.

Study notes:
- The “common” event-class layer exists to share logic across writer/internal variants.
- Default payload is always a structure, which is why many APIs assume structural payload semantics.
