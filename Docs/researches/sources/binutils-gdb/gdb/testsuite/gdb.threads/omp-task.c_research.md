# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/omp-task.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/omp-task.c`
Purpose: OpenMP task variable-scope test. Important symbols: recursive `foo(int n)`, task clause mix `shared/private/firstprivate`, local vars `share1/2/3`, `priv1/2`, `fpriv`. Integration role: lets GDB inspect task-frame data and recursive updates. Risk: task scheduling order is runtime-dependent, though correctness is not timing-critical here.
