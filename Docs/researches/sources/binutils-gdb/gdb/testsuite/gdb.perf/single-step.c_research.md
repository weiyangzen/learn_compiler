# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/single-step.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/single-step.c`
Instruction-stepping workload. Global `volatile int flag = 1` keeps `main` in a loop doing integer/FP work on locals `d` and `f`. No dependencies. Integration role is a stable body for repeated `stepi` measurements.
