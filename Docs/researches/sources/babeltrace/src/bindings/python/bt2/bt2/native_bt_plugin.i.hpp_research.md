# Research: sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_plugin.i.hpp

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_plugin.i.hpp`
- Purpose: defensive wrappers for plugin discovery/version APIs so SWIG never receives uninitialized output pointers.
- Important symbols: `bt_bt2_plugin_get_version()`, `bt_bt2_plugin_find()`, `bt_bt2_plugin_find_all()`, `bt_bt2_plugin_find_all_from_file()`, `bt_bt2_plugin_find_all_from_dir()`.
- Integration/risks: all wrappers set output pointers to `NULL` on non-success; `bt_bt2_plugin_get_version()` also nulls `extra` when version metadata is unavailable.
