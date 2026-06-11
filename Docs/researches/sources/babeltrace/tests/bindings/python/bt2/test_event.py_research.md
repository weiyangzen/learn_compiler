# Research: sources/babeltrace/tests/bindings/python/bt2/test_event.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_event.py`
- Purpose: exercises event/message objects, including field access across payload, specific context, common context, packet context, stream linkage, and default clock snapshots.
- Important symbols: `_const_ev_msg()` builder, helper mutators `_ec_payload_fc_cfg`, `_ec_fc_cfg`, `_pkt_fc_cfg`, and expected field-name lists.
- Dependencies: `bt2`, `pytest`, `types`, local `utils`, and internal modules for field/stream/event-class/clock-snapshot types.
- Integration role: constructs miniature source components and real event messages to verify the Python event facade over trace/stream/packet metadata and field lookup rules.
- Risks/study notes: `event.__getitem__`, iteration order, and merged field namespace semantics are central; tests assume a specific field resolution order across payload, specific context, common context, and packet context; absence of a default clock class must raise `ValueError`.
