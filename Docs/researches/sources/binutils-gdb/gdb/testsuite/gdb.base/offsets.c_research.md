# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/offsets.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/offsets.c`
Defines global `big_struct` with a huge leading `char` array and trailing `long second`. Integration role is testing large field offsets within structures and debug-info offset handling; risk is compile/debug-info size pressure.
