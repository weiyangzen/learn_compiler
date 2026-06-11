# Research: sources/babeltrace/include/babeltrace2/plugin/plugin-dev.h

Source group: `group-000004-289344b2018c`
Grouped report: `Docs/researches/groups/group-000004-289344b2018c_research.md`

## `sources/babeltrace/include/babeltrace2/plugin/plugin-dev.h`

Purpose: developer-facing macro layer for defining Babeltrace plugins inside shared objects. It turns C declarations into linker-visible descriptor tables that the runtime plugin loader can scan, covering plugin metadata, lifecycle hooks, and source/filter/sink component-class registration.

Important symbols/configuration:
- `BT_PLUGIN_MODULE()` is the required bootstrap. It emits dummy section entries, declares begin/end linker symbols for four descriptor sections, and exports `__bt_get_begin/end_section_*()` accessors used by the loader.
- `BT_PLUGIN_WITH_ID()`/`BT_PLUGIN()` create `struct __bt_plugin_descriptor`; `_WITH_ID` variants support non-C-identifier names and multiple plugins per `.so`.
- `BT_PLUGIN_*_WITH_ID` macros attach plugin attributes through `struct __bt_plugin_descriptor_attribute`: description, author, license, version, init, finalize.
- `BT_PLUGIN_{SOURCE,FILTER,SINK}_COMPONENT_CLASS(_WITH_ID)` create `struct __bt_plugin_component_class_descriptor` with mandatory method pointers (`msg_iter_next` for source/filter, `consume` for sink).
- Large families of `BT_PLUGIN_*_COMPONENT_CLASS_*_METHOD(_WITH_ID)` and `..._DESCRIPTION/..._HELP` macros attach optional methods and docs via `struct __bt_plugin_component_class_descriptor_attribute`.
- Visibility and binary layout matter: `_BT_HIDDEN`, `_BT_EXPORT`, `__attribute__((packed))`, `section(...)`, `used`, and Clang ASan suppression on globals.
- Section naming is platform-specific: Mach-O uses `__DATA,...` sections and `section$start$...`/`section$end$...`; other targets use ELF-style `__start___...`/`__stop___...`.

Dependencies:
- Pulls component and iterator method typedefs from `graph/component-class-dev.h` and `graph/message-iterator-class.h`.
- Relies on `types.h` for base status codes (`__BT_FUNC_STATUS_*`), `bt_bool`, shared public types, and `bt_component_class_type`.

Integration role:
- This is the ABI bridge between plugin author code and the runtime loader declared in `plugin-loading.h`.
- The loader never needs explicit registration calls; it walks emitted linker sections containing descriptor-pointer arrays.

Risks:
- Macro protocol is strict: `BT_PLUGIN_MODULE()` must come first, IDs must be unique per scope, and `_WITH_ID`/non-`_WITH_ID` forms must be used consistently.
- Binary compatibility depends on exact struct packing, section names, and symbol visibility; toolchain or linker differences are high-risk.
- Duplicated semicolon-emitting macros like seek-method setters can behave awkwardly in unusual macro contexts.
- Windows handling is minimal for visibility; actual section/linker behavior is not shown here.

Study notes:
- The key mental model is “declarative metadata via global objects in custom sections”.
- Read the internal structs at the bottom first; the public macros above are mostly code generators for those layouts.
- Custom plugin/component IDs exist mainly for multi-plugin shared objects and non-identifier names.
