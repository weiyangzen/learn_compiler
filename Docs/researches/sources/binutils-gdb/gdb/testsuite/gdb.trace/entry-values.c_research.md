# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/entry-values.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/entry-values.c`
Purpose: checks trace/entry-value handling through `bar -> foo` with explicit assembler labels. Important symbols: `foo_label`, `bar_label`, `global1`, `global2`, `end`. Dependencies/role: labels expose exact PC anchors independent of source line mapping; globals change before the call chain to make entry-state inspection meaningful. Risks/study notes: `foo` ignores its args except for frame metadata purposes.
