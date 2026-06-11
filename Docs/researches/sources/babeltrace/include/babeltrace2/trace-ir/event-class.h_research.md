# Research: sources/babeltrace/include/babeltrace2/trace-ir/event-class.h

Source group: `group-000004-289344b2018c`
Grouped report: `Docs/researches/groups/group-000004-289344b2018c_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/event-class.h`

Purpose: public trace-IR metadata API for creating and configuring event classes within a stream class, including identity, logging metadata, associated field-class schemas, and user attributes.

Important symbols/configuration:
- Opaque type: `bt_event_class`.
- Creation APIs are split by stream-class ID assignment mode:
  - `bt_event_class_create()` when IDs are automatic.
  - `bt_event_class_create_with_id()` when caller supplies a unique numeric ID.
- Ownership/container access: `bt_event_class_borrow_stream_class(_const)`.
- Core properties:
  - Immutable after creation: numeric ID via `bt_event_class_get_id()`.
  - Optional metadata: namespace, name, UID, log level, EMF URI.
  - Schema-bearing properties: payload field class and specific context field class.
  - User attributes map.
- Log levels are enumerated in `bt_event_class_log_level`, spanning syslog-like severities plus detailed debug scopes.
- Setter status enums mostly model allocation failure for copied strings or field-class attachment.

Dependencies:
- Depends on `types.h` for opaque stream/field/value types, property availability, and MIP-conditioned annotations.
- Field-class setters rely on broader trace-IR field-class rules, especially structural field classes and link constraints.

Integration role:
- Event classes are schema nodes under stream classes; event instances in `event.h` are materializations of this metadata.
- Payload/specific-context field classes drive the shape of actual event fields exposed at runtime.

Risks:
- Correct creation path depends on `bt_stream_class_assigns_automatic_event_class_id()`; using the wrong constructor violates documented preconditions.
- Field classes must not already belong elsewhere, and recursive link rules must be honored before attachment.
- Successful attachment freezes field classes, so later schema mutation is blocked.
- Namespace/UID APIs are MIP 1 only; UUID is MIP 0 only, so mixed-version code paths are error-prone.
- There is a small documentation quality risk: `bt_event_class_set_uid()` says “UID of the stream class” although the parameter is an event class.

Study notes:
- Separate the three layers mentally: stream class owns event classes; event class owns field-class schemas; event instances own actual field values.
- Numeric ID is part of stream-class-local identity, while namespace/name/UID are descriptive or globally identifying metadata depending on MIP.
