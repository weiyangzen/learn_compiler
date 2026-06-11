# Research: sources/binutils-gdb/gold/testsuite/ifuncvar3.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncvar3.c`
Purpose: runtime driver for the IFUNC-in-global-variable test. It calls `bar()` and asserts `didit == 1`; integration is simple end-to-end proof that the IFUNC-backed initializer resolved to `doit`. Study note: the assertion is the whole test.
