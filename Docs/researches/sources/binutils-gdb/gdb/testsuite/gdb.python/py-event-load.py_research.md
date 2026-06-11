# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-event-load.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-event-load.py`
Free-objfile event hook. It connects `free_objfile_handler` to `gdb.events.free_objfile` and stores `event.objfile.username` into global `freed_objfile`; the visible dependency is on GDB assigning `username` on the objfile before the free event fires.
