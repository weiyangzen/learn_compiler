# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cond-failure.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cond-failure.c`
Purpose: C++ breakpoint-condition testcase involving overloaded `foo(int)` and `foo(char)`. Important details are the multi-location breakpoint on the overloaded `foo(char)` definition and the single-location breakpoint inside `bar`; study note is that condition parsing/evaluation must distinguish location sets correctly.
