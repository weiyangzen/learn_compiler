# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_trace_class.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_trace_class.i.hpp`
- Purpose: same pattern as `native_bt_trace.i.hpp`, but for trace-class destruction listeners.
- Important symbols/deps: `trace_class_destroyed_listener()` and `bt_bt2_trace_class_add_destruction_listener()`.
- Integration/risks: listener callables are refcount-retained on successful registration; callback exceptions are downgraded to logged warnings.
