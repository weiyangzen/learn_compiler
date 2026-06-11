# Research: sources/babeltrace/include/babeltrace2/plugin/plugin-loading.h

Source group: `group-000004-289344b2018c`
Grouped report: `Docs/researches/groups/group-000004-289344b2018c_research.md`

## `sources/babeltrace/include/babeltrace2/plugin/plugin-loading.h`

Purpose: public runtime API for discovering, loading, inspecting, and reference-counting plugins and plugin sets from shared objects, Python files, default search paths, or static registration.

Important symbols/configuration:
- Opaque types: `bt_plugin`, `bt_plugin_set`.
- Discovery APIs:
  - `bt_plugin_find()` loads a single plugin by logical plugin name.
  - `bt_plugin_find_all()` scans default locations plus static plugins.
  - `bt_plugin_find_all_from_file()`, `bt_plugin_find_all_from_dir()`, `bt_plugin_find_all_from_static()` target explicit sources.
- Status enums consistently map to shared status codes: `*_OK`, `*_NOT_FOUND`, `*_MEMORY_ERROR`, `*_ERROR`.
- Search-path controls are explicit booleans: env var `BABELTRACE_PLUGIN_PATH`, user dir, system dir, static plugins.
- Property accessors expose name, description, author, license, path, version.
- Component-class accessors expose counts plus borrow-by-index and borrow-by-name for source/filter/sink classes.
- Reference helpers/macros: `bt_plugin_get_ref()/put_ref()`, `BT_PLUGIN_PUT_REF_AND_RESET`, `BT_PLUGIN_MOVE_REF`, and equivalent plugin-set APIs.

Dependencies:
- Depends on `types.h` for `bt_bool`, `bt_property_availability`, `__BT_NOEXCEPT`, shared status codes, and component-class opaque types.

Integration role:
- Consumes artifacts emitted by `plugin-dev.h` for shared/static plugins.
- Acts as the repository boundary for component-class discovery before graph construction uses those classes.

Risks:
- Plugin name is logical metadata, not filename; callers must not assume filesystem naming conventions.
- Duplicate plugin names are silently ignored in “find all” flows after the first load.
- Directory traversal order is explicitly undefined for `bt_plugin_find_all_from_dir()`, so results should not be order-sensitive.
- Error-handling semantics are easy to misuse: `fail_on_load_error = BT_FALSE` can mask broken plugins during discovery.
- Borrowed references from plugin sets remain valid only while the set is unmodified.

Study notes:
- This API is two-layered: discovery returns `bt_plugin`/`bt_plugin_set`; then the caller resolves component classes from each plugin.
- “Static plugin” is treated uniformly at the API level even though it has no path.
- Version is informational only; no compatibility enforcement is implied here.
