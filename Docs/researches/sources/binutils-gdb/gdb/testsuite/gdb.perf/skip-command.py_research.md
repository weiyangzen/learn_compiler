# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-command.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-command.py`
Perf driver for source-level `step`. It warms up with 10 steps, then measures stepping `1x..4x` of `self.step`. Depends on the perftest framework and GDB Python API. Integration role parallels `single-step.py` but at command semantics rather than raw instruction stepping.
