# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/loc.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/loc.s`
Purpose: debug line directive coverage with large spacing. Important symbols: `.file 1 "loc.s"`, `.loc 1 3`, `.loc 1 5`, `.space 40000`. Dependencies/integration: exercises dwarf line-table emission across large address deltas. Risks/study: relevant to later `write.c` debug-frag handling.
