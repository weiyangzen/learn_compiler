# Research: sources/binutils-gdb/ld/testsuite/ld-arm/fdpic-main-m.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/fdpic-main-m.s`
Purpose: Thumb FDPIC main executable fixture with PLT, GOT, GOTFUNCDESC, GOTOFFFUNCDESC, and FUNCDESC relocations. Integration: pairs with `fdpic-shared-m.s`; risks center on preserving `r9` as FDPIC/GOT base across calls.
