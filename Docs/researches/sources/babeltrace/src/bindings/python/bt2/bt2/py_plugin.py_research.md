# Research: sources/babeltrace/src/bindings/python/bt2/bt2/py_plugin.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/py_plugin.py`
- Purpose: Python plugin authoring support. It marks user component classes for export, records plugin metadata, and loads plugin modules by path for the native plugin system.
- Important symbols: `plugin_component_class()`, `register_plugin()`, `_PluginInfo`, `_try_load_plugin_module()`, and `_plugin_infos` cache.
- Dependencies/integration: uses `inspect` to find classes with `_bt_plugin_component_class`, hashes the plugin file path into a unique module name, and stores component class native addresses in `plugin_info.comp_class_addrs`.
- Risks/study notes: module loading mutates `sys.modules` directly; duplicate loads are cached by path. `addr` collection assumes component classes already expose a native class object.
