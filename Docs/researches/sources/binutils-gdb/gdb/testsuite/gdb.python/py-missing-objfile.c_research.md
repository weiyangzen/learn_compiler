# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-objfile.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-objfile.c`
Executable side of missing-objfile/core tests. It references `foo()`, touches `global_exec_var`, and aborts in `dump_core()` to generate a core where executable and library objfiles can be considered missing and restored.
