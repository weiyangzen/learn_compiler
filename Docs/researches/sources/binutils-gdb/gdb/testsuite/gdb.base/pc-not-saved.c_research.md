# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/pc-not-saved.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/pc-not-saved.c`
Defines `break_bt_here()` with several filler branches and a call to `other_func()`, then calls it from `main`. Integration role is backtrace/unwind robustness when return PC may not yet be saved at some stop points; the body exists mainly to generate a nontrivial prologue/body split.
