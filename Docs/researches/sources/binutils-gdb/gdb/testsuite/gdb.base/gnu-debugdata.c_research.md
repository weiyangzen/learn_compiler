# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gnu-debugdata.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gnu-debugdata.c`
Triggers `SIGSEGV` via `raise(SIGSEGV)` inside static `debugdata_function`. Integration role is testing `.gnu_debugdata`-related symbolization/backtraces on a crashing process; risk is intentional signal termination.
