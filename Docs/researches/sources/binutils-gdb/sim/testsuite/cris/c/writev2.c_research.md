# Research: sources/binutils-gdb/sim/testsuite/cris/c/writev2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/writev2.c`
Negative `writev` test using fd `99`; it accepts either `EBADF` or simulator-specific `EINVAL`. Study note: the comment documents known divergence from host/Linux.
