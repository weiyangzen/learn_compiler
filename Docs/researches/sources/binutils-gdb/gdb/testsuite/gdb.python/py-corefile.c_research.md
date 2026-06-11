# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-corefile.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-corefile.c`
Core-dump generator for corefile API tests. `main` calls `abort()` from `<stdlib.h>`, so test success depends on environment settings like core-size limits and platform core-dump support rather than program logic.
