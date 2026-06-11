# Research: sources/binutils-gdb/sim/testsuite/cris/c/pipe6.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe6.c`
Paired large-write scenario with a reader thread: child writes `pipemax * 100` and expects `-1/EFBIG`, parent still reads the first byte and reaps the child. Role is rare-path coverage for partial delivery before oversize rejection; risk is heavy dependence on simulator-internal pipe buffering policy.
