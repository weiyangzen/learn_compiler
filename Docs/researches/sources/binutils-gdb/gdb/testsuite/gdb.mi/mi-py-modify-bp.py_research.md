# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-py-modify-bp.py

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-py-modify-bp.py`
Debugger-side Python script importing `gdb`, taking the first breakpoint from `gdb.breakpoints()`, and toggling its `thread` and `inferior` attributes between concrete values and `None`. Its integration role is validating MI/Python breakpoint property mutation; the main assumption is that a breakpoint already exists at script execution time.
