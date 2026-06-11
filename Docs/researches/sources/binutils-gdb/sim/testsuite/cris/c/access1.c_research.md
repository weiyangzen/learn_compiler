# Research: sources/binutils-gdb/sim/testsuite/cris/c/access1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/access1.c`
Linux-only CRIS libc/syscall test for `access(2)`: checks executable read/write/execute access on `argv[0]` and permission failures on `/dev/null`, expecting `errno == EACCES` for execute. It integrates with the simulator’s Linux syscall emulation and uses metadata comments to constrain harness expectations.
