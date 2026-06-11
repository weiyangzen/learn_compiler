# Research: sources/babeltrace/src/bindings/python/bt2/bt2/message.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/message.py`
Purpose: message wrapper hierarchy for events, stream/packet boundaries, inactivity, and discarded-item messages, including default clock snapshot access. Important symbols: `_MessageConst/_Message`, `_MessageWithDefaultClockSnapshot`, per-message subclasses, `_DiscardedMessage*`, and `_create_from_ptr()`. Dependencies/integration: composes `event`, `stream`, `packet`, `clock_snapshot`, and `native_bt` message APIs. Risks/study notes: visible bug risk at the end of the file: `_MESSAGE_TYPE_TO_CLS` is defined twice, and the second definition overwrites the mutable mapping with const classes, so `_create_from_ptr()` will always return const wrappers from this excerpt.
