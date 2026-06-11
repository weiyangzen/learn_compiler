# Research: sources/binutils-gdb/sim/testsuite/cris/c/getcwd1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/getcwd1.c`
Small Linux-only `getcwd` error-path test: passing `(void *) -1` should fail with `EFAULT`. Its role is validating host-pointer fault reporting in syscall emulation.
