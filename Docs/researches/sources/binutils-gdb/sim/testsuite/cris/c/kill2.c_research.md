# Research: sources/binutils-gdb/sim/testsuite/cris/c/kill2.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/kill2.c`
Suicide test using `kill(getpid(), SIGABRT)`, with metadata expecting simulator stop on signal 6. The printed `undead` path is intentionally unreachable and acts as a failure indicator.
