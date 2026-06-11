# Research: sources/binutils-gdb/ld/plugin.h

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/plugin.h`
Public `ld`-side declaration surface for plugin support. Exposes state flags (`report_plugin_symbols`, `no_more_claiming`) and lifecycle entry points such as `plugin_opt_plugin`, `plugin_load_plugins`, `plugin_maybe_claim`, and cleanup/read hooks. Depends on `lang_input_statement_type` from linker internals without pulling in full plugin API headers. Study note: this is the narrow interface other linker files use to avoid depending on `plugin.c` internals.
