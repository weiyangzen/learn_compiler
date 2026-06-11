# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-command.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-command.cc`
C++ stepping/skip-command workload. `func()`, class `c`, and `call_me(int,c)` are invoked inside `while (flag)` so GDB can measure stepping behavior when skipping selected functions/constructors. Depends on C++ object construction and a volatile loop control. Integration role is to exercise step-over/skip on mixed free-function and temporary-object calls.
