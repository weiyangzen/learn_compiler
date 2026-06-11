# Research: sources/babeltrace/src/bindings/python/bt2/bt2/value.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/value.py`
- Purpose: full Python object model for Babeltrace values, covering scalar, array, and map types with Pythonic behavior and native refcount ownership.
- Important symbols: creation helpers (`create_value()`, `_create_from_ptr*()`), base classes (`_ValueConst`, `_Value`), numeric/integral/string/container subclasses, `ArrayValue`, `MapValue`, and type maps `_TYPE_TO_OBJ` / `_TYPE_TO_CONST_OBJ`.
- Dependencies/integration: wraps native `bt_value_*` APIs, uses `native_bt.value_map_get_keys()` from `native_bt_value.i.hpp`, and is widely reused for params, user attributes, query results, environments, and field metadata.
- Risks/study notes: `None` is mapped to native `bt_value_null`, but null const values are exposed to Python as `None`, not as a wrapper object. Many operators delegate directly to stored native values, making these wrappers feel like built-in Python numbers/strings/containers.
