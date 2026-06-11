# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint.py`
Rich finish-breakpoint test script. It defines `MyFinishBreakpoint`, `TestBreakpoint`/`TestFinishBreakpoint`, `TestExplicitBreakpoint`, and `SimpleFinishBreakpoint`, checking stop filtering, `return_value`, stack commands (`gdb.execute("where 1")`), explicit frame binding, and `out_of_scope` callbacks. Risks/study notes: constructor calls can raise `ValueError`, and behavior differs when the target frame exits via abnormal control flow.
