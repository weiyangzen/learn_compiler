# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-markers.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-markers.c`
Companion helper definitions for inline tests. `bar` and `marker` are concrete breakpoint targets, `inlined_fn` is an always-inline helper, and `noinline` calls it from an out-of-line frame. Depends on extern globals `x`, `y`, `z`. Integration role is separating inline callee definitions from the main driver TU.
