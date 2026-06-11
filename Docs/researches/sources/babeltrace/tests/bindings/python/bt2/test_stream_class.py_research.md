# Research: sources/babeltrace/tests/bindings/python/bt2/test_stream_class.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_stream_class.py`
- Purpose and role: comprehensive stream-class configuration matrix for names, packet/event context field classes, default clock class, user attributes, automatic IDs, packet support, discarded-event/discarded-packet support, and event-class container behavior.
- Risks and study notes: this file encodes a lot of policy coupling, especially around “support X” flags versus “have default clock snapshots for X”; invalid combinations are expected to fail early, so it acts as a core specification for stream-class constructor validation.
