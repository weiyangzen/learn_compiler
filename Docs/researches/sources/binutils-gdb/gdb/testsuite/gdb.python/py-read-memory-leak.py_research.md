# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-read-memory-leak.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-read-memory-leak.py`
Leak detector for inferior memory buffers. It uses `gdb_leak_detector`, disables bytecode generation, reads 4096 bytes from `px` via `Inferior.read_memory`, and drops the reference in `deallocate`; the test surface is Python/GDB memoryview lifetime management.
