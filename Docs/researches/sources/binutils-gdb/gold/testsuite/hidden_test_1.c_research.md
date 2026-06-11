# Research: sources/binutils-gdb/gold/testsuite/hidden_test_1.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/hidden_test_1.c`
Purpose: shared-library side of a visibility test. It declares `main_default`, `main_hidden`, `main_internal`, `main_protected` and calls all of them from `lib1()`; integration is to force relocations/references against every ELF visibility class. Risk/study: behavior under test is entirely link/load-time, not source-level correctness.
