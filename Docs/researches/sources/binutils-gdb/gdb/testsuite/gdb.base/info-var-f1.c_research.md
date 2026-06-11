# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/info-var-f1.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/info-var-f1.c`
One side of `info variables` tests. It includes `info-var.h`, defines several array variables with varying `const` placement, local static `f1_var`, and returns `global_var + get_offset() + f1_var`; integration role is variable declaration formatting and cross-file variable enumeration.
