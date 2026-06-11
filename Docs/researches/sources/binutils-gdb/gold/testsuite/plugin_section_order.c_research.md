# Research: sources/binutils-gdb/gold/testsuite/plugin_section_order.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_section_order.c`
Purpose: simpler linker plugin for reordering function sections and creating a unique segment. It registers claim/all-symbols-read hooks, collects `_Z3foov/_Z3barv/_Z3bazv` `.text.*` sections into `section_list`, then calls `update_section_order` and `unique_segment_for_sections`; integration is the engine for `plugin_final_layout` tests. Risk/study: global `section_list`/`num_entries` mean the plugin is stateful across files.
