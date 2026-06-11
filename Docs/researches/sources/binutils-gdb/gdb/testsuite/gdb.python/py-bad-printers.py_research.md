# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-bad-printers.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-bad-printers.py`
Pretty-printer script intentionally violating the children-iterator protocol in two different ways. `BadChildrenContainerPrinter1` yields a bare string instead of `(name, value)`, and `BadChildrenContainerPrinter2` yields tuples with a non-string first element; both are registered for `^container$`. Depends on `gdb.printing`. Study focus is GDB’s error handling for misbehaving Python printers.
