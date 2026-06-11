# Research: sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld-d.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/d10v/t-ae-ld-d.s`
Alignment-exception test for direct `ld`: sets DMAP to instruction memory, installs an interrupt check for `VEC_AE`, performs aligned then misaligned loads at `0x4000`/`0x4001`, and expects control transfer to `test_ld`. Role is exception-vector correctness for misaligned direct loads.
