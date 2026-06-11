# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-bt.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-bt.c`
Purpose: stepping/backtrace test that ensures a breakpoint on the very first instruction of `hello()` is actually hit. It defines `hello()`, then calls it indirectly through function pointer `ptr` from `main`, with comments explaining a powerpc64le entry-point nuance. Study note: indirect call is a portability workaround for entry-point/prologue differences.
