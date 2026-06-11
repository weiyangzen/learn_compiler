# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-core-files-1.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-core-files-1.c`
Crash/corefile target with nested calls `main -> baz -> bar -> abort`. Depends on `<stdlib.h>`. Study note: the extra frame depth helps distinguish this core from the companion variant.
