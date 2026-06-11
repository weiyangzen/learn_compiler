# Research: sources/babeltrace/tests/lib/test-plugins.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-plugins.cpp`
- Purpose/key symbols: Broad plugin API smoke tests: file/dir discovery, environment-based search, plugin metadata, component-class discovery, query execution, and graph instantiation. Helpers `intEnvVar()` and `testPluginPath()` support fixture setup.
- Dependencies/integration: Uses `glib` env helpers, `fmt`, C++ plugin/query/graph wrappers, and test plugins under `PLUGINS_DIR`. The `SfsPluginFixture` caches a plugin set for repeated metadata/class tests.
- Risks/study notes: Confirms plugin initialize/finalize hooks via env vars, validates version/author/license/path metadata, and checks `BABELTRACE_PLUGIN_PATH` parsing. Directory count permits `.la` variance, so some platform/build variability is expected.
