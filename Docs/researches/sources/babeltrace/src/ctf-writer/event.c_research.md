# Research: sources/babeltrace/src/ctf-writer/event.c

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/event.c`
Purpose: implements event creation, validation against trace/stream/event-class field types, field instantiation, freezing, setters/getters for event fields, and payload/context serialization.

Important symbols/configuration:
- `bt_ctf_event_common_validate_types_for_create()` gathers packet/stream/event field types and calls `bt_ctf_validate_class_types()`.
- `bt_ctf_event_common_create_fields()` materializes header, stream-event-context, context, and payload fields from validated field types.
- `bt_ctf_event_common_initialize()` is the core constructor: checks stream-class attachment, validates single clock-class usage, validates types, optionally auto-maps clock classes, creates fields, replaces validated type copies back into owning objects, freezes stream class, sets `stream_class->clock_class`, and marks stream/event class valid.
- `bt_ctf_event_set_*()` functions enforce “hot” mutability and exact field-type equality with registered types.
- `bt_ctf_event_serialize()` serializes event context and payload fields.

Dependencies/integration:
- Deeply coupled to `stream-class`, `trace`, `validation`, `field-types`, `fields`, and `clock-class`.
- This is the point where abstract field-type schemas become concrete event field instances.

Risks:
- Initialization has complex ownership transfer and cleanup paths; regressions here will likely be refcount bugs or leaked temporary validated types.
- `bt_ctf_event_set_header()` unconditionally dereferences `event->common.header_field->field`; if an event has no header wrapper, this path is unsafe.
- Validation and auto-mapping depend on external helpers not shown here; this file assumes they correctly canonicalize type trees and clock mappings.

Study notes:
- Event creation is also a schema finalization step: it freezes the stream class and marks classes valid.
- The event keeps a direct class reference until parented into a stream, then relies on shared ancestry for lifetime.
