# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub.py`
Pretty printer that manually decodes `S` layout. `SPrinter.to_string` uses `gdb.lookup_type("char").pointer()` and `int` pointer arithmetic to skip the vtable pointer and read `m_i`; major risk is ABI dependence on object layout and vptr position.
