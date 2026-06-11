# Research: sources/babeltrace/src/bindings/python/bt2/bt2/message_iterator.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/message_iterator.py`
Purpose: iterator layer for consuming messages from connected ports and for implementing Python-authored source/filter iterators. Important symbols: `_UserComponentInputPortMessageIterator`, `_MessageIteratorConfiguration`, `_UserMessageIterator`, native callback bridges (`_bt_next_from_native`, `_bt_can_seek_*`, `_bt_seek_*`), and helper constructors for all message kinds. Dependencies/integration: central junction among `port`, `message`, `stream`, `packet`, `clock_class`, `event_class`, `component`, and `native_bt`. Risks/study notes: buffered native message ranges are invalidated on seek; user iterator contracts are partly convention-based (`__next__`, optional seek methods, `_user_finalize`), and many message creation helpers enforce stream-class packet/clock/discarded-item invariants in Python before calling native constructors.
