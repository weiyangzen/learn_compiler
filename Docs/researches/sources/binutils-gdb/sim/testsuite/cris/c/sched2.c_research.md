# Research: sources/binutils-gdb/sim/testsuite/cris/c/sched2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sched2.c`
Checks `sched_getparam` fills `sched_priority == 0` for the current process and returns success. Important detail: the struct is pre-filled with `-1` to verify actual writes.
