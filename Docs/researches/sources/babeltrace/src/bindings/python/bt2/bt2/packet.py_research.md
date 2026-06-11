# Research: sources/babeltrace/src/bindings/python/bt2/bt2/packet.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/packet.py`
- Purpose: Python wrappers for packet objects, exposing owning stream and optional packet context field.
- Important symbols: `_PacketConst` and mutable `_Packet`; they bind `packet_get_ref/put_ref`, `packet_borrow_stream[_const]`, and `packet_borrow_context_field[_const]`.
- Integration/risks: context fields are created as unique objects tied to packet lifetime via owner refs. `context_field` can be absent and returns `None`.
