# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-color-leak.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-color-leak.py`
Leak test for the `gdb.Color` Python API object. It disables bytecode generation, subclasses `gdb_leak_detector`, allocates `gdb.Color("red")`, and deallocates by clearing the Python reference. Depends on `gdb_leak_detector.py` and `gdb.Color`. Study note: success condition is printed `"PASS"` by the base detector.
