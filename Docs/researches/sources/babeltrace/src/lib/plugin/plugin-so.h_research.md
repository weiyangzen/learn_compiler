# Research: sources/babeltrace/src/lib/plugin/plugin-so.h

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/plugin/plugin-so.h`
Purpose: defines shared-object-plugin-specific state shared across loader and generic plugin code. Important symbols are `struct bt_plugin_so_shared_lib_handle`, `struct bt_plugin_so_spec_data`, and loader entry points for file/static loading. Integration role: private ABI between `plugin.c`, `plugin-so.c`, and logging; risk is mainly lifetime coupling between plugin objects and shared library handles.
