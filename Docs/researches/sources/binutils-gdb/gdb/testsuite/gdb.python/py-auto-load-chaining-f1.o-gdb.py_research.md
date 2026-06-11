# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-auto-load-chaining-f1.o-gdb.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-auto-load-chaining-f1.o-gdb.py`
Auto-load script for the `f1.o` object. It prints tracing messages, derives the sibling `-f2.o` filename by regex substitution, reads `region_2` from the inferior, and executes `add-symbol-file` for the second object. Depends on `gdb`, `re`, and the main test having allocated executable regions. Risk/study: filename regex and symbol/address assumptions are fragile by design.
