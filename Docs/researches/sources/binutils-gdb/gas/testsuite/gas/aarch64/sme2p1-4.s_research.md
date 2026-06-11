# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-4.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-4.s`
Positive SME2.1 single-vector `movaz` test from horizontal and vertical ZA tile banks into scalar `zN.{b,h,s,d,q}` vectors. It covers edge `z` registers, several ZA bank numbers (`za0h`, `za15v`, etc.), and width-specific valid column ranges; integration role is validating tile-to-vector encoding and operand checking. Study note: this is the scalar-vector counterpart to the tuple `movaz` tests.
