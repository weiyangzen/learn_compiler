# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-sync-interp.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-sync-interp.c`
Attach/stack-depth target for synchronous interpreter tests. It nests `foo3 -> foo2 -> foo1 -> sleep(100)`, giving GDB time to attach and a stable multi-frame stack to inspect.
