# Research: sources/binutils-gdb/gold/testsuite/protected_main_3.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/protected_main_3.cc`
Purpose: alternative `t2()` implementation that calls `f1()` expecting the executable override value `2`. Integration is to test a mixed scenario where one call site is outside the protected-defining DSO and therefore should use normal interposition. Risk/study: contrasts directly with `protected_3.cc`.
