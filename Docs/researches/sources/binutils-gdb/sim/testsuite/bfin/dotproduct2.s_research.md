# Research: sources/binutils-gdb/sim/testsuite/bfin/dotproduct2.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dotproduct2.s`
This is the pipelined/lsetup version of the same vector dot product. It hoists the first loads before `loop1`, then uses a parallel MAC/load form inside the hardware loop and finishes with one final MAC after the loop before checking the split result words. Study value: this is a good example of Blackfin loop pipelining idioms compared to the scalar `dotproduct.s` version.
