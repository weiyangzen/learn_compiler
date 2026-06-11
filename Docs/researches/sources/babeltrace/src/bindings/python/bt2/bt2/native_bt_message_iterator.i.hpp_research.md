# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_message_iterator.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_message_iterator.i.hpp`
- Purpose: small safety wrappers around native message-iterator creation/next APIs for Python bindings.
- Important symbols: `bt_bt2_message_iterator_create_from_message_iterator()`, `bt_bt2_message_iterator_create_from_sink_component()`, `bt_bt2_get_user_component_from_user_msg_iter()`, `create_pylist_from_messages()`, `get_msg_range_common()`, and `bt_bt2_self_component_port_input_get_msg_range()`.
- Integration/risks: ensures output pointers are nulled on failure so SWIG OUT typemaps do not wrap garbage. `get_msg_range_common()` returns `(status, list-or-None)` instead of raising; caller logic must inspect status.
