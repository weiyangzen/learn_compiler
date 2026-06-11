# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/return-3.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return-3.c`
Purpose: exercise `return` handling when a non-inlined function (`foo`) contains an always-inlined helper (`bar`). Key state is static global `c`; `foo` increments it once via inline code and once directly, then `main` prints the result using `stdio.h`. Risk/study note: this is mainly about inline-frame/debug-info interactions, so attribute honoring by the compiler matters.
