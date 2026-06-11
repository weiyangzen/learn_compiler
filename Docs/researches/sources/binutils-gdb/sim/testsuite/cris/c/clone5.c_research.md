# Research: sources/binutils-gdb/sim/testsuite/cris/c/clone5.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/clone5.c`
Negative test for unsupported clone forms: calls `clone` with flags `0`, expects simulator-visible “Unimplemented clone syscall” behavior and signal stop per metadata, though the source also handles `ENOSYS`. This makes it a harness/error-path validation more than a normal functional test.
