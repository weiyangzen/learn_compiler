# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-event-load.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-event-load.c`
Shared-library load/unload driver for event tests. It conditionally uses `dlopen`/`dlclose` or Windows `LoadLibrary`/`FreeLibrary`, with `libname` meant to be patched by the `.exp`; risks are platform loader differences and lack of error checking on the handle.
