# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-lutv2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-lutv2.s`
Positive test for `movt` writes into `zt0` and `luti4` loads from `zt0` into contiguous or explicitly listed byte tuples. It includes both stride-1 and stride-4 destination spellings plus raw `.inst` words that should decode as invalid because `sz != 00`; integration-wise this hits parser, encoder, and decode-side legality. Study note: the explicitly listed stride-1 tuple is a useful contrast with the contiguous range syntax.
