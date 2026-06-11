# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-exception.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-exception.py`
Python listener registering for `new_objfile` and deliberately executing invalid command `print a` once. `MyListener` tracks `processed_objfile` to avoid repeats. Depends on `gdb.events.new_objfile`. Study focus is how GDB reports Python-triggered command exceptions during event callbacks.
