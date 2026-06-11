# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-3.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-3.s`
Positive SME2.1 acceptance test for `movaz` from `za.{b,h,s,d}` array slices into 2-register and 4-register vector tuples. It systematically covers valid widths, tuple sizes, row selectors, edge tuple starts, and `vgx2`/`vgx4` modifiers; this is core parser/encoder coverage for the array-to-vector move path. Study note: the file shows that `.d` forms are the most constrained, with only a few legal row/column combinations.
