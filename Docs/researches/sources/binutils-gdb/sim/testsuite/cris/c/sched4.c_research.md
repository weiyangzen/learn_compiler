# Research: sources/binutils-gdb/sim/testsuite/cris/c/sched4.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sched4.c`
Parallel to `sched3.c` but for `sched_setparam`; success requires priority `0`, failure requires `EINVAL` for `5`. Study note: it checks both return codes and input-struct preservation.
