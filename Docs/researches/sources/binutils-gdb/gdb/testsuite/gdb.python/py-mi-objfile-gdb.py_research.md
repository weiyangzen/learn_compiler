# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-objfile-gdb.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-objfile-gdb.py`
UI-output redirection regression script. It intentionally nests `gdb.execute(..., to_string=True)` with a parameter change (`set width 101`) and then runs `list -q main`, testing console-stream behavior while MI is current UI output.
