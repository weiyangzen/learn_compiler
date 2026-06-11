# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/backtrace.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/backtrace.py`
Perftest driver for repeated `bt` measurements. Class `BackTrace` warms up with two `bt`s, then runs `bt <depth>` 14 times per sample while varying dcache line size and inverse total size via GDB commands. Depends on `perftest.TestCaseWithBasicMeasurements` and the in-process `gdb` module. Integration role is measuring debugger cache sensitivity during backtraces.
