# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-abort-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-abort-lib.c`
Purpose: shared library that aborts when entered. It exports `callee()` calling `abort()`, depending on `stdlib.h`. Study note: good for testing stop reporting when a signal originates in DSO code.
