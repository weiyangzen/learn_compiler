# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/maint-info-inline-frames-and-blocks.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/maint-info-inline-frames-and-blocks.c`
Constructs a noinline `normal_func` that calls two always-inline helpers `inline_func_a` and `inline_func_b`, with `global_var` increments before, during, and after. Integration role is maintenance-command introspection of inline frames and lexical blocks; the “After inline function” comment marks a useful boundary.
