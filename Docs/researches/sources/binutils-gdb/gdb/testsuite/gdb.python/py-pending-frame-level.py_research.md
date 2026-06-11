# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-pending-frame-level.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pending-frame-level.py`
Unwinder that never claims frames but prints each `pending_frame.level()` with function name. It uses architecture register descriptors to read `pc`, `gdb.block_for_pc` to resolve the function, and registers globally; the core study point is the visibility/meaning of pending-frame levels during unwinder sniffing.
