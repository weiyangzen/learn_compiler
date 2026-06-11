# Research: sources/binutils-gdb/gold/testsuite/initpri2.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/initpri2.c`
Purpose: tests correct ordering when mixing `.init_array`/`.fini_array` with legacy `.ctors`/`.dtors`. Key configuration is explicit section names such as `.init_array.01005` and `.ctors.64528`, with state transitions through `count`; integration is to verify gold’s combined ordering rules. Risk/study: depends on exact numeric priority mapping between ctor/dtor and init_array conventions.
