# Research: sources/binutils-gdb/sim/testsuite/cris/c/pipe5.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe5.c`
Simulator-specific oversized-write failure test: allocates `100 * pipemax`, writes it to a pipe with no reader, and expects simulator termination plus `EFBIG` semantics if execution continued. Study note: comments explicitly say this diverges from host/Linux behavior and exists to exercise a simulator-only TRT path.
