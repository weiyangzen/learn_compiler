# Research: sources/binutils-gdb/sim/testsuite/cris/c/exitg1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/exitg1.c`
Direct syscall test for `exit_group(2)`: prints `exit_group`, invokes `SYS_exit_group`, and aborts if execution continues. Integration target is Linux syscall emulation rather than libc wrappers.
