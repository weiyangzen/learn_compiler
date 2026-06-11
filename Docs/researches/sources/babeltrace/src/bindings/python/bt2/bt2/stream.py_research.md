# Research: sources/babeltrace/src/bindings/python/bt2/bt2/stream.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/stream.py`
- Purpose: Python wrappers for streams, including mutable creation of packets and user attributes.
- Important symbols: `_StreamConst` exposes `cls`, `name`, `id`, `trace`; `_Stream` adds `create_packet()`, `_set_name()`, and user-attribute mutation.
- Dependencies/integration: depends on `stream_class`, `trace`, `packet`, and `user_attributes` mixins; packet creation uses `native_bt.packet_create()`.
- Risks/study notes: `create_packet()` explicitly checks `self.cls.supports_packets` before calling native code, keeping policy on the Python side as well as native side.
