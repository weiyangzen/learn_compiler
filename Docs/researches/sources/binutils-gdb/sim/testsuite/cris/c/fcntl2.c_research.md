# Research: sources/binutils-gdb/sim/testsuite/cris/c/fcntl2.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/fcntl2.c`
Quiet-ENOSYS version of `fcntl1.c`, using simulator option `--cris-unknown-syscall=enosys-quiet` so the program should keep running and print `ENOSYS` then `xyzzy`. It validates configurable unknown-syscall behavior.
