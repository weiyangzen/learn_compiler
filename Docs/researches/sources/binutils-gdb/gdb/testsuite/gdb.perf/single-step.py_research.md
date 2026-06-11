# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/single-step.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/single-step.py`
Perf driver for `stepi`. `SingleStep` warms up by stepping `self.step` instructions, then measures stepping `1x..4x` that amount. Depends on GDB Python API and perftest framework. Study note: measurement id is the number of instructions stepped.
