# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/stack-protector.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/stack-protector.c`
Purpose: minimal stack-protector stepping/breakpoint target. `foo(int)` returns `a + 7` at a marked line, and `main` returns `foo(5)`. Study note: compiler-added canary/prologue/epilogue code is the real subject.
