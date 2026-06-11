# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-shlib-func.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-shlib-func.cc`
Purpose: main executable for the shared-library function breakpoint test. Symbols/deps: declares `extern int foo();`, calls it, and returns the result. Role/risks/notes: exercises cross-module symbol resolution for `foo`; runtime behavior is intentionally trivial.
