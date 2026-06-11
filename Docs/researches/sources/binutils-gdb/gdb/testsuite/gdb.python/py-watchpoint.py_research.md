# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-watchpoint.py

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-watchpoint.py`
Defines `MyBreakpoint`, a Python `gdb.Breakpoint` subclass created as a watchpoint on expression `"i"`. `stop` increments `self.n`, prints a counter, and returns `False`, so the test checks Python-side watchpoint callbacks and non-stopping behavior; integration depends on `py-watchpoint.c` providing the symbol.
