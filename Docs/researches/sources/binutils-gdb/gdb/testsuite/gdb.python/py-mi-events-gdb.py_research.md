# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-events-gdb.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-events-gdb.py`
Tests event-handler output capture while MI is active. Stop/continue handlers save `gdb.execute("info break", False, True)` into globals instead of printing directly, checking that to-string redirection behaves correctly under MI UI output.
