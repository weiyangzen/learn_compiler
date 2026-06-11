# Research: sources/binutils-gdb/sim/testsuite/cris/c/thread3.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/thread3.c`
Simple multi-thread yield test: two worker threads each call `sched_yield()` repeatedly and must join successfully. Study note: it validates cooperative thread switching, not data races or locking.
