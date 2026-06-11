# Research: sources/babeltrace/src/bindings/python/bt2/bt2/event.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/event.py`
Purpose: event wrapper exposing an event as both a typed object and a mapping over visible root fields. Important symbols: `_EventConst`, `_Event`, `cls`, `packet`, `stream`, `common_context_field`, `specific_context_field`, `payload_field`, plus mapping methods `__getitem__`, `__iter__`, `__len__`. Dependencies/integration: composes `field`, `packet`, `stream`, and `event_class` wrappers over borrowed native pointers, using owner pointers/ref callbacks to keep nested fields alive safely. Risks/study notes: lookup precedence is payload, then specific context, then common context, then packet context; duplicate field names across roots are de-duplicated during iteration, which is convenient but can hide ambiguity.
