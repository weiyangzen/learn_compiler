# Research: sources/binutils-gdb/sim/testsuite/cris/c/clone3.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/clone3.c`
Checks that parent `exit(0)` does not kill a cloned child using shared VM/files/signal state: child spins with `sched_yield()` then prints `pass`. This is a lifecycle/emulation correctness test for thread/process teardown.
