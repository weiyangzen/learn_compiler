# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sss-bp-on-user-bp-2.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sss-bp-on-user-bp-2.c`
Purpose: breakpoint-on-user-breakpoint edge case using labels and inline asm on one line. `test()` contains `label:` and `label2:` around `asm("nop")`, and `main` just calls `test()`. Study note: the single-line requirement matters for breakpoint location coalescing.
