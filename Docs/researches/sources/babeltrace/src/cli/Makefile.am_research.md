# Research: sources/babeltrace/src/cli/Makefile.am

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/cli/Makefile.am`
- Purpose: Automake definition for building the `babeltrace2` CLI and optionally embedding builtin plugins.
- Important symbols/configuration: `plugin_archive_builtin` macro uses `$(LD_WHOLE_ARCHIVE)` / `$(LD_NO_WHOLE_ARCHIVE)` so linker-retained plugin descriptor sections are not discarded. `ENABLE_BUILT_IN_PLUGINS`, `ENABLE_VENDOR_FMT`, `ENABLE_DEBUG_INFO`, and `BABELTRACE_BUILD_WITH_MINGW` control major link behavior.
- Dependencies/integration: CLI links core libs (`argpar`, `autodisc`, `param-parse`, `string-format`, `common`, `logging`) and either `libbabeltrace2.la` or `libbabeltrace2-builtin.la`. When builtin plugins are enabled, it also links plugin convenience archives and shared convenience libraries needed by those plugins.
- Risks/study notes: static embedding relies on linker semantics, especially `--whole-archive` and `--no-as-needed`; if those settings are wrong, the CLI may build but report no embedded plugins at runtime.
