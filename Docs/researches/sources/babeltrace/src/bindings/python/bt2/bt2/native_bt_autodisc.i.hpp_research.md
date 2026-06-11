# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_autodisc.i.hpp

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_autodisc.i.hpp`
Purpose: SWIG/C++ bridge function that exposes automatic source-component discovery results to Python as a `bt_value` map. Important symbols/configuration: `bt_bt2_auto_discover_source_components()`, result schema (`status` and `results`), use of `bt_python_bindings_bt2_log_level`, and explicit error propagation with thread-local native errors plus `PyErr_NoMemory()`. Dependencies/integration: binds `autodisc/autodisc.h`, `common/common.h`, GLib allocation, plugin-set APIs, and bt_value construction APIs. Risks/study notes: ownership/error handling is intricate; the function temporarily steals/restores current-thread errors to ensure `"status"` can still be inserted into the result map even on failure.
