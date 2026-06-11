# Research: sources/babeltrace/src/lib/trace-ir/stream-class.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/stream-class.c`
- Implements stream-class construction, metadata/property setters/getters, event-class collection management, field-class attachment for packet/event common context, default clock assignment, support flags, freezing, user attributes, and refs.
- Important symbols: `create_stream_class_with_id()`, `bt_stream_class_set_packet_context_field_class()`, `bt_stream_class_set_event_common_context_field_class()`, and support toggles for packets/discarded events/discarded packets/default clock snapshots. Field-class setters resolve paths, mark structure roots, retain them, and freeze them.
- Dependencies include trace classes, event classes, field classes, clock classes, value maps, and resolver logic. Integration role is central: streams connect trace classes to event classes, packet schema, event common schema, and the default clock.
- Risks/study notes: support-flag setters encode nontrivial invariants (for example default clock snapshots require a default clock class, discarded packets require packet support); these preconditions are easy to break if future code mutates related fields directly instead of using the APIs.
