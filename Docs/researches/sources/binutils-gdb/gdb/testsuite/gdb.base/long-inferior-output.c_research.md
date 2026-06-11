# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/long-inferior-output.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/long-inferior-output.c`
Prints over 70KB of line-buffered output, tracking total bytes in `total_bytes`. Integration role is testing GDB handling of large inferior stdout volumes, especially over pipes; risk is output flooding by design.
