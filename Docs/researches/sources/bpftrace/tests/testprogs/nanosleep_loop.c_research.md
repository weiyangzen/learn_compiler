# Research: sources/bpftrace/tests/testprogs/nanosleep_loop.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/nanosleep_loop.c`
Purpose: tight loop issuing `SYS_nanosleep` 10,000 times with 100 ms sleep duration derived from floating-point nanoseconds math. Integration role: synthetic syscall load generator for tracing/timing tests.
