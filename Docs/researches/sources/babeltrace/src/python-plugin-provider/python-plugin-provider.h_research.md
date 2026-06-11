# Research: sources/babeltrace/src/python-plugin-provider/python-plugin-provider.h

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/python-plugin-provider/python-plugin-provider.h`
- Purpose: exported declaration for Python-plugin file loading.
- Important symbols/config: `bt_plugin_python_create_all_from_file(const char *path, bool fail_on_load_error, struct bt_plugin_set **plugin_set_out)`.
- Dependencies: Babeltrace public headers, `stdbool.h`.
- Integration role: provider API surface for the rest of the library/plugin discovery code.
- Risks: interface exposes plugin discovery by file only; status semantics are integer/Babeltrace-style rather than richer typed errors.
- Study notes: success returns a plugin set, not a single plugin, although current implementation creates at most one plugin per file.
