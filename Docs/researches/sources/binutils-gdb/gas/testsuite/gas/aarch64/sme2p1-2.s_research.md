# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-2.s`
Positive SME2.1 test for strided `luti2` and `luti4` in 2-register and 4-register forms over `.b` and `.h`. Important patterns include spaced tuples like `{ z0.b, z8.b }` and `{ z0.b, z4.b, z8.b, z12.b }`, source lane selection from `zN[...]`, and edge tuples near `z31`; integration role is parser/encoder coverage for the SME2.1 strided lookup extension. Study note: lane-index ranges differ between 2-register and 4-register forms, which the file makes visible.
