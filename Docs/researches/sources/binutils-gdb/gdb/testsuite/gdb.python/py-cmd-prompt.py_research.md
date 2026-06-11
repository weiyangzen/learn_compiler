# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-prompt.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-prompt.py`
Python listener that, on first `new_objfile`, adds a second inferior, switches to it, tries `target remote <port>`, then switches back. Depends on `gdb.execute` and GDB inferior management. Risk/study: `self.port` defaults to `"uninitialized"`, so the harness must patch it before use.
