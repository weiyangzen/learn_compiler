# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-inferior-leak.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-inferior-leak.py`
Leak detector around `gdb.Inferior` objects using helper module `gdb_leak_detector`. It disables `.pyc` writes, hooks `gdb.events.new_inferior`, allocates via `add-inferior`, parses command output with regex, then removes the inferior; main risk is dependence on exact command output format.
