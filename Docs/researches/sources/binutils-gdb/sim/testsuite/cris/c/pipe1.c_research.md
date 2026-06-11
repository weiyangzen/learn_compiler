# Research: sources/binutils-gdb/sim/testsuite/cris/c/pipe1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe1.c`
Simple leak test: creates and closes `filemax * 10` pipes to ensure descriptors are reclaimed. Role is pipe/open-fd bookkeeping validation; no interprocess semantics are exercised.
