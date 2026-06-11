# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_trace.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_trace.i.hpp`
- Purpose: bridge for trace destruction listeners from native callbacks into Python.
- Important symbols: `trace_destroyed_listener()` and `bt_bt2_trace_add_destruction_listener()`.
- Integration/risks: successful registration `Py_INCREF`s the callable so native callbacks can outlive the caller. Failure inside the listener is logged and cleared; failure to allocate the SWIG pointer aborts the process.
