# Research: sources/binutils-gdb/sim/testsuite/cris/c/readlink11.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink11.c`
Wrapper over `readlink2.c` with quiet-`ENOSYS` and custom `argv0`; purpose is to verify unsupported `readlink` behavior can degrade to user-visible `ENOSYS` without simulator abort. Real logic is inherited from `readlink2.c`.
