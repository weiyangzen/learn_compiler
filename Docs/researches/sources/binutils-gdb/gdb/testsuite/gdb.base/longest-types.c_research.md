# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/longest-types.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/longest-types.c`
Declares `struct foo` with an absurdly large array field `buf[0xffff000000]` and small trailing `buf2`. Integration role is testing GDB’s handling of extreme type sizes/overflow boundaries; risk is compile/debug-info limits rather than runtime behavior.
