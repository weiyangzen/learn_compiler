# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-user-regs.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-user-regs.py`
Two unwinders that claim the `bar` frame and add saved `pc`/`sp` registers using either register descriptors or string names. `FrameId`, `TestUnwinder`, and `pending_frame.create_unwind_info` are central; study point is the supported forms for `add_saved_register`.
