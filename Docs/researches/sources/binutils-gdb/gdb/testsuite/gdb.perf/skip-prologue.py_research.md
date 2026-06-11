# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-prologue.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-prologue.py`
Perf driver repeatedly creating and deleting breakpoints on `f1` and `f2`. It flushes the code cache between measurement rounds by toggling `set code-cache`. Depends on GDB Python API. Study note: breakpoint creation itself is the measured operation because it triggers prologue analysis.
