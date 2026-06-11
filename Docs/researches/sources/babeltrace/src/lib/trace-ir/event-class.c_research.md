# Research: sources/babeltrace/src/lib/trace-ir/event-class.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/event-class.c`
- Implements event-class construction, metadata setters/getters, field-class attachment, freezing, user-attribute management, and refcount helpers.
- Important symbols: `create_event_class_with_id()`, `event_class_id_is_unique()`, `bt_event_class_set_specific_context_field_class()`, `bt_event_class_set_payload_field_class()`, and `_bt_event_class_freeze()`. Both field-class setters resolve cross-references via `bt_resolve_field_paths()`, then mark the structure as a scope root and freeze it.
- Dependencies span stream classes, field classes, value maps, object pools, and field-path resolution. Each event class owns an `event_pool` used by event recycling code.
- Risks/study notes: lifecycle code explicitly clears `scope`/`event_class` back-pointers before dropping field-class refs, so that relationship is important for safe teardown; `bt_event_class_create_with_id()` lacks an obvious explicit non-null precondition for `stream_class` before dereferencing its flags.
