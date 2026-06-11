# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-addr.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-addr.py`
Frame decorator regression test where `function()` returns a raw PC address instead of a name. `Function_Returns_Address` plus `Frame_Filter` check that GDB’s frame-filter machinery handles non-string function designators without crashing; compatibility code handles Python 2/3 iterator differences.
