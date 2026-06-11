# Research: sources/babeltrace/src/lib/plugin/plugin-so.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/plugin/plugin-so.c`
Purpose: loads shared-object plugins, parses descriptor sections, constructs plugin/component-class objects, and keeps shared-library handles alive while component classes survive. Important symbols are `bt_plugin_so_shared_lib_handle_*`, `bt_plugin_so_init()`, `bt_plugin_so_create_all_from_sections()`, `bt_plugin_so_create_all_from_file()`, the global `component_class_list`, and `bt_plugin_so_on_add_component_class()`. Dependencies: GModule, plugin descriptor section symbols, component-class/message-iterator-class builders, and destroy listeners; integration role is the native plugin loader and descriptor-to-runtime-object bridge. Risks/study notes: this code is dense and ABI-sensitive, especially the mapping of descriptor attribute enums to function pointers; lifetime management of `so_handle` through component classes is the key mechanism preventing unloaded code pointers.
