# Research: sources/binutils-gdb/sim/testsuite/cris/c/clone6.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/clone6.c`
Same source as `clone5.c`, but simulator option `--cris-unknown-syscall=enosys-quiet` changes behavior to quiet `ENOSYS`, so the program should print `ENOSYS` and continue to `xyzzy`. This directly tests simulator policy configuration around unknown syscalls.
