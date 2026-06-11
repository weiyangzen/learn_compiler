# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_error.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_error.i.hpp`
- Purpose: converts native `bt_error` / `bt_error_cause` objects to Python strings using Babeltrace formatting helpers.
- Important symbols/deps: `bt_bt2_format_bt_error_cause()` and `bt_bt2_format_bt_error()` call `format_bt_error_*()` with width `80`, current Python bindings log level, and no color, then wrap the result with `PyString_FromString`.
- Integration/risks: thin presentation layer for Python exceptions or debugging; assumes formatter always returns non-null and frees returned GLib strings with `g_free()`.
