# Research: sources/babeltrace/tests/bindings/python/bt2/test_message.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_message.py`
- Purpose and role: broad message-model coverage for stream, packet, event, inactivity, discarded-events, and discarded-packets messages using `_create_all_msgs()` with a custom source iterator; it verifies both no-clock and default-clock-class paths, plus optional stream beginning/end clock snapshots.
- Risks and study notes: this file encodes many configuration invariants from `create_stream_class()` into message behavior: missing clock classes must raise on snapshot access, discarded counts cannot be zero, discarded message snapshots must be present or absent consistently, and begin/end snapshot ordering is validated, so it is a key integration point between stream-class config and const downstream message views.
