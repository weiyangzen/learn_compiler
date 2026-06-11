# Research: sources/binutils-gdb/gold/testsuite/protected_4.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/protected_4.cc`
Purpose: negative protected-symbol case. It declares protected `f1()` but does not define it, and `f2()` calls `f1()`; integration is likely to test relocation/error handling for undefined protected references. Study note: no checker is shown here, but the source clearly sets up that edge case.
