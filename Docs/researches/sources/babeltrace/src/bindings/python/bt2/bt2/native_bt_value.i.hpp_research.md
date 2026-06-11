# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_value.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_value.i.hpp`
- Purpose: native helper to enumerate map keys into a Babeltrace array value for Python-side map iteration.
- Important symbols: `bt_value_map_get_keys_data`, `bt_value_map_get_keys_cb()`, and `bt_value_map_get_keys()`.
- Integration/risks: `value.py` uses this to build a stable key list iterator. On iteration failure it drops the partially built array with `BT_VALUE_PUT_REF_AND_RESET`.
