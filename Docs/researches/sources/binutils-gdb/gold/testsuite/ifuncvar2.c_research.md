# Research: sources/binutils-gdb/gold/testsuite/ifuncvar2.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncvar2.c`
Purpose: intermediate consumer that initializes global function pointer `f` to hidden IFUNC `foo`. It exports `bar()` calling `f()`; integration is to force relocation of a global data initializer referencing an IFUNC. Risk/study: this is a linker/loader data-relocation case, not code relocation.
