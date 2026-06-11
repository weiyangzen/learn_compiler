# Research: sources/binutils-gdb/gold/testsuite/plugin_layout_with_alignment.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_layout_with_alignment.sh`
Purpose: oracle for plugin-driven alignment-aware ordering. `check()` asserts exact observed order of four symbols per flavor in `plugin_layout_with_alignment.stdout`; integration is a direct validation of the plugin’s sort comparator. Risk/study: it verifies final symbol order only, not raw alignment values.
