# Research: sources/babeltrace/tests/bindings/python/bt2/test_event_class.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_event_class.py`
- Purpose: tests creation and const access of event classes from stream classes.
- Important symbols: fixtures `sc` and `const_ec`, plus use of `sc.create_event_class(...)`.
- Coverage: default creation, explicit/invalid IDs, specific context and payload field classes, name, `emf_uri`, `log_level`, user attributes, and back-reference to `stream_class`.
- Dependencies: `bt2`, `pytest`, local `utils`, and internal value/field-class/event-class/stream-class modules.
- Integration role: validates event-class metadata assembly and how a mutable event class becomes a const event class when observed through a generated event message.
- Risks/study notes: several tests assert `len(sc) == 0` after failed creation, so failure atomicity is part of the expected behavior; const-vs-mutable type conversions are a recurring theme.
