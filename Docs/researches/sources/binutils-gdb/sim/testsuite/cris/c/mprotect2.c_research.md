# Research: sources/binutils-gdb/sim/testsuite/cris/c/mprotect2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/mprotect2.c`
Wrapper around `mprotect1.c` with `#sim: --cris-unknown-syscall=enosys-quiet`; purpose is to verify the quiet-`ENOSYS` policy suppresses trap output while letting user code print `ENOSYS` and `xyzzy`. Dependency and behavior are entirely inherited from `mprotect1.c`.
