# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/exception.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/exception.cc`
Purpose: core exception-handling testcase with caught, rethrown, and uncaught exceptions. Symbols/deps: `foo`, `bar` with C linkage declaration/definition, `catcher`, and nested `try` blocks in `main()`. Role/risks/notes: the final `foo(20)` is intentionally uncaught, so abnormal termination is expected.
