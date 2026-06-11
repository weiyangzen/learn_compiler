# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/start.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/start.c`
Purpose: simple `start`/stepping target with two helpers. Globals and helpers `foo()`/`bar()` increment/decrement `x`, and `main()` calls them before returning. Study note: enough structure to test stopping at `main` and stepping into/out of small functions.
