# Research: sources/babeltrace/tests/cli/bt_plugin_list_plugins.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/bt_plugin_list_plugins.py`
- Purpose: minimal Python plugin used by CLI `list-plugins` tests to expose one source, one filter, and one sink with plugin metadata.
- Key symbols/config: `ThisIsASource`, `ThisIsAFilter`, `ThisIsASink`; decorators `@bt2.plugin_component_class`; `bt2.register_plugin(..., version=(1, 2, 3, "bob"), description=..., author=..., license=...)`.
- Dependencies/integration/risks: depends only on `bt2`; integration target is plugin discovery and output formatting. Component bodies are intentionally inert, so failures here would indicate plugin registration or CLI rendering issues, not graph execution logic.
