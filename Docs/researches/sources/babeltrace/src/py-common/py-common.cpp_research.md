# Research: sources/babeltrace/src/py-common/py-common.cpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/py-common/py-common.cpp`
- Purpose: shared Python/C++ helpers for formatting Python exceptions/tracebacks and converting Python string lists.
- Important symbols/config: `py_str_list_to_gstring()`, `bt_py_common_format_tb()`, `bt_py_common_format_exception()`, `bt_py_common_format_current_exception()`, and `btPyStrListToVector()`.
- Dependencies: CPython C API, GLib `GString`, Babeltrace logging/assert macros, C/C++ shared headers.
- Integration role: common bridge used when native code needs user-readable Python error text or light list conversion.
- Risks: returned `const char *` values from `btPyStrListToVector()` borrow Python string storage, so caller must ensure Python objects outlive the vector’s use. Error formatting helpers depend on the standard `traceback` module and may log/print nested Python errors if formatting itself fails.
- Study notes: `bt_py_common_format_current_exception()` preserves the Python error indicator by fetch/normalize/restore, which is important for callers that want diagnostics without altering interpreter state.
