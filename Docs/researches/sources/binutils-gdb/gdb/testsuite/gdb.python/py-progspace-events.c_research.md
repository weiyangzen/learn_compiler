# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-progspace-events.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-progspace-events.c`
Fork-based progspace event target. `create_child()` forks, parent and child each execute distinct functions with `breakpt()` calls, and the parent waits; this gives GDB progspace creation/free transitions tied to multi-process execution.
