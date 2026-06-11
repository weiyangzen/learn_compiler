# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/inline-frame-cycle-unwind.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/inline-frame-cycle-unwind.c`
Builds an alternating `normal_func`/always-inline `inline_func` recursion controlled by `level_counter`, stopping at a deep inline frame. Integration role is to create a realistic inline-frame stack for the companion custom unwinder to corrupt; important globals are `global_var` and `level_counter`. Risk is recursion depth assumptions tied to the Python unwinder script.
