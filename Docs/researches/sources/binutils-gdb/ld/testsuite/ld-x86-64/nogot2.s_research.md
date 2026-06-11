# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/nogot2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/nogot2.s`
Purpose: loads `_GLOBAL_OFFSET_TABLE_(%rip)` into `%rcx`. Integration role is direct GOT base materialization test. Study point: unlike GOTPCREL symbol loads, this references the GOT anchor symbol itself.
