# Research: sources/binutils-gdb/gold/testsuite/plugin_new_section_layout.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_new_section_layout.c`
Purpose: linker plugin using the `new_input` API to reorder sections in plugin-generated files and assign them to a unique segment. Important interfaces are `LDPT_GET_INPUT_SECTION_*`, `LDPT_UPDATE_SECTION_ORDER`, `LDPT_ALLOW_UNIQUE_SEGMENT_FOR_SECTIONS`, and callback `new_input_hook`; integration is to detect `.text.*` sections for `_Z3foov/_Z3barv/_Z3bazv`, order them, and map them into `.text.plugin_created_unique`. Risk/study: it assumes exactly three matching sections.
