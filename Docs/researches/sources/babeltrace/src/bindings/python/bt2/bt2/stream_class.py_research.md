# Research: sources/babeltrace/src/bindings/python/bt2/bt2/stream_class.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/stream_class.py`
- Purpose: Python wrappers for stream classes and their event-class collections, plus mutable stream-class configuration and event-class creation.
- Important symbols: `_StreamClassConst` is a mapping from event-class ID to event class and exposes MIP-gated metadata (`namespace`, `uid`, default clock, packet/event context FCs). `_StreamClass` adds `create_event_class()` and many `_set_*` mutators plus `_validate_create_params()`.
- Dependencies/integration: relies on `bt2_utils` MIP checks, `event_class`, `field_class`, `clock_class`, and `user_attributes`; `trace_class.py` uses this to build stream classes.
- Risks/study notes: many consistency rules are enforced in Python before native creation, especially around packet support, discarded events/packets, and clock snapshots. MIP version materially changes which properties are legal.
