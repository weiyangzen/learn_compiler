# Research: sources/binutils-gdb/sim/testsuite/cris/c/stat7.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/stat7.c`
Bad-pointer test for `lstat(NULL, &buf)` allowing either `EINVAL` or `EFAULT` because simulator and Linux differ. Study note: the test intentionally accepts both behaviors.
