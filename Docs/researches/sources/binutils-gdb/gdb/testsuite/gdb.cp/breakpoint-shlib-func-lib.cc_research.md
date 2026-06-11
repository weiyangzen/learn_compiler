# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-shlib-func-lib.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-shlib-func-lib.cc`
Purpose: shared-library side of a breakpoint test. Symbols/deps: defines only `int foo()` with an in-source breakpoint marker; it is meant to be linked against `breakpoint-shlib-func.cc`. Role/risks/notes: isolates symbol loading and shared-library breakpoint placement, with no behavioral complexity.
