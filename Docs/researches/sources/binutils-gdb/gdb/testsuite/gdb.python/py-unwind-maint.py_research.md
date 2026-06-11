# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-maint.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-maint.py`
Tests unwinder registration semantics. It registers a global unwinder, verifies duplicate registration raises `RuntimeError` when `replace=False`, then replaces it and adds a progspace-scoped unwinder; the emphasis is administration behavior, not unwinding logic.
