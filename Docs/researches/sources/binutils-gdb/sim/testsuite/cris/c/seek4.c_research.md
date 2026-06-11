# Research: sources/binutils-gdb/sim/testsuite/cris/c/seek4.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/seek4.c`
Regression test that invalid negative seek from current position returns `-1/EINVAL` and does not corrupt stream position, proven by a subsequent full-file read. Study point: this is a state-preservation test after syscall failure.
