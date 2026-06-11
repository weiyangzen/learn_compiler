# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-inline.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-inline.py`
Minimal finish-breakpoint class for inline-frame tests. `MyFinishBreakpoint.stop` prints the captured `return_value` and always stops, so the interesting behavior is whether GDB can place/trigger it correctly in inline contexts.
