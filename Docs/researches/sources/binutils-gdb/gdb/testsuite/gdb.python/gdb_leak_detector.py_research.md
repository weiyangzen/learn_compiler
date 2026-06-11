# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/gdb_leak_detector.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/gdb_leak_detector.py`
Reusable Python leak-test base class for GDB Python API objects. It uses `tracemalloc`, file-based filters, `_do_test(clear)` snapshots, and `run()` logic that expects zero retained bytes when references are cleared and non-zero retained bytes when references are kept. Depends on `gdb`, `tracemalloc`, and filesystem paths. Study note: subclasses only need to implement `allocate`/`deallocate` by storing and clearing Python references.
