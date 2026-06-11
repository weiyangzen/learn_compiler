# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-invalidarg.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-invalidarg.py`
Global frame-filter test that reverses function names and, for `end_func`, appends the value of local `str`. `Reverse_Function` and `FrameFilter` rely on `FrameDecorator.function()` and `inferior_frame().read_var`; risk is that this intentionally produces odd names to stress command argument parsing and display code.
