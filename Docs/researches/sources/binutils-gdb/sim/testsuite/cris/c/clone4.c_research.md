# Research: sources/binutils-gdb/sim/testsuite/cris/c/clone4.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/clone4.c`
Stress test for clone/thread limits: repeatedly allocates stacks and clones children until failure, expecting `errno == EAGAIN` once enough threads exist. It is useful for resource-limit emulation and has a deliberate heuristic threshold (`i < 60` considered too early).
