# Research: sources/babeltrace/src/bindings/python/bt2/bt2/event_class.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/event_class.py`
Purpose: shared/mutable wrappers for event class metadata and field-class associations. Important symbols: `EventClassLogLevel`, `_EventClassConst`, `_EventClass`, MIP-gated properties (`namespace`, `uid`), field-class accessors, and `_validate_create_params()`. Dependencies/integration: relies on `native_bt` for metadata access/setters, on `field_class` wrappers for payload/specific-context schemas, on `user_attributes` mixins, and on lazy `_bt2_stream_class()` import to avoid circular imports. Risks/study notes: many properties are MIP-sensitive through `bt2_utils._check_mip_ge/_check_mip_eq`; the excerpt stops at validation helpers and setters, so constructor/create flows are outside this prompt.
