# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_query_exec.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_query_exec.i.hpp`
- Purpose: wrapper around query executor creation with optional Python method-data.
- Important symbols/deps: `bt_bt2_query_executor_create()` forwards to `bt_query_executor_create_with_method_data()` after translating `Py_None` to `NULL`.
- Integration/risks: minimal glue; lifetime of non-null `py_obj` is handled in Python `QueryExecutor`, not here.
