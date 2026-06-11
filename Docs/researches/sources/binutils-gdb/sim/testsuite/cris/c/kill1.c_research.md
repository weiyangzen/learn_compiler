# Research: sources/binutils-gdb/sim/testsuite/cris/c/kill1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/kill1.c`
Basic `kill` permission test: attempts to signal PID 1 with `SIGTERM` and `SIGABRT`, expecting `EPERM` both times. This is a syscall/error-code environment check.
