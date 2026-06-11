# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-deletion.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-deletion.py`
Finish-breakpoint chaining test. `MyBreakpoint` on `"subroutine"` creates a `MyFinishBreakpoint` each stop, and the finish breakpoint only stops when `return_value == 4`; study note is that deletion/cleanup semantics are the real subject, not the printed output.
