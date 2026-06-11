# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/func-ptrs.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/func-ptrs.c`
Exercises calling through a mutable function pointer. `incr`, `decr`, `sentinel`, and global `int (*calc)(int) = incr` provide both target functions and a stable call site from `main`; GDB can inspect pointer targets and step through indirect calls. Risk is low, but behavior assumes `calc` stays initialized to `incr`.
