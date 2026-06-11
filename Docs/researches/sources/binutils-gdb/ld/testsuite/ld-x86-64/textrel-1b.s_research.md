# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/textrel-1b.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/textrel-1b.s`
Purpose: defines `_start` and read-only object `ptr` containing pointer to `foo`. Integration role is classic textrel/rodata relocation test. Risk/study note: pointer in `.rodata` may force relocations depending on output mode.
