# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-debug.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-debug.py`
Missing-debug handler test harness using `gdb.missing_debug.MissingDebugHandler`. It defines configurable `handler`, `exception_handler`, `log_handler`, `Mode`, and `register`; the key behaviors are returning `None`/`True`/`False`/path strings, renaming files when asked, counting calls, and logging handler order. Risks: file operations mutate test fixtures, and semantics depend on GDB’s handler chaining.
