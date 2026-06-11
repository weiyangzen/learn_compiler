# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-integral.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-integral.py`
Simple global pretty-printer hook for `time_t`. `TimePrinter` formats seconds with `asctime(gmtime(...))`; dependency is on `val.type.name == "time_t"`, so stripped/basic type handling is intentionally minimal.
