# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-read-memory-leak.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-read-memory-leak.c`
Memory-read leak fixture exposing a static 4096-byte object `x` and pointer `px`. There is no runtime work; the paired Python file repeatedly reads memory to check Python object lifetime/leaks.
