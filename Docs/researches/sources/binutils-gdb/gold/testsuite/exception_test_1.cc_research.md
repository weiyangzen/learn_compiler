# Research: sources/binutils-gdb/gold/testsuite/exception_test_1.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/exception_test_1.cc`
Implements `t1()` which calls `f1()` inside a `try` and returns true only if the exception is caught before `i` is set to `1`. This is the catcher side of the cross-boundary exception test.
