# Research: sources/binutils-gdb/sim/testsuite/cris/c/fcntl1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/fcntl1.c`
Negative syscall test for unsupported `fcntl` command `42`, expecting simulator-visible “Unimplemented fcntl” stop behavior via metadata even though the code also checks for `ENOSYS`. This is another policy/error-path testcase.
