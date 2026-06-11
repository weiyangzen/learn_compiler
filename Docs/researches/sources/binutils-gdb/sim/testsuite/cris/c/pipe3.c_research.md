# Research: sources/binutils-gdb/sim/testsuite/cris/c/pipe3.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe3.c`
Descriptor-exhaustion test for `pipe()`: loops until creation fails and expects `EMFILE`, again allowing some slack before failure. Integration role is validating simulator TRT/error translation on pipe allocation pressure.
