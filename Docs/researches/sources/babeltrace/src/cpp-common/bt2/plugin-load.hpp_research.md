# Research: sources/babeltrace/src/cpp-common/bt2/plugin-load.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/plugin-load.hpp`
- Purpose: exception-throwing wrappers for plugin discovery/loading from name, file, or directory.
- Important symbols: `findPlugin()`, `findAllPluginsFromFile()`, `findAllPluginsFromDir()`.
- Dependencies/integration: uses `CStringView`, `ConstPlugin`, `ConstPluginSet`, and wrapper exceptions; returns shared wrappers that adopt library-owned refs without incrementing.
- Risks/study notes: “not found” is modeled as an empty shared wrapper, while load/memory failures throw; unexpected status values still abort through `bt_common_abort()`.
