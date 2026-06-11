# Research: sources/binutils-gdb/gold/testsuite/incremental_test_2.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/incremental_test_2.c`
Purpose: second input for the incremental-link metadata test. It defines global `b = 1` and `main()` checking `t1(b) == 0`; integration is to create a cross-object reference from `main` to `t1` and `b`. Risk/study: return code becomes a trivial runtime sanity check.
