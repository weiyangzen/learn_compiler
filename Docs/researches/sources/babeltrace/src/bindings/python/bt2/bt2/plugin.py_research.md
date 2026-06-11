# Research: sources/babeltrace/src/bindings/python/bt2/bt2/plugin.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/plugin.py`
- Purpose: high-level Python API for plugins and their component-class collections, plus discovery helpers.
- Important symbols: `_PluginVersion`, `_PluginComponentClasses` mapping/iterator hierarchy, `_Plugin`, `_PluginSet`, and top-level `find_plugins_in_path()`, `find_plugins()`, `find_plugin()`.
- Dependencies/integration: wraps native plugin discovery wrappers from `native_bt_plugin.i.hpp`; component class lookups create generic component-class wrappers through `bt2_component`.
- Risks/study notes: collections are lazy and name-based; `version` returns `None` when metadata is unavailable. Discovery treats native `NOT_FOUND` as `None`, while other failures go through `_handle_func_status()`.
