# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sme2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sme2.s`
Positive SME2 BFloat16 tuple test for `bfmax`, `bfmaxnm`, `bfmin`, `bfminnm`, and `bfclamp` over pair and quad `.h` groups. It covers tuple+scalar and tuple+tuple forms, edge groups near `z31`, and several nontrivial legal operand combinations; this is the acceptance counterpart to the SME2 BF16 negative test. Study note: `bfclamp` is asymmetric, so compare its operand roles carefully against the max/min families.
