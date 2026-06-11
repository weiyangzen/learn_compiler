# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-inline.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-inline.py`
Dummy unwinder that reads every register from `pending_frame.architecture().register_names()` and never claims the frame. It tests that Python unwinder sniffing works across inline frames and that register reads/casts do not explode unexpectedly.
