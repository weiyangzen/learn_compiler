# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-lutv2-illegal.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-lutv2-illegal.s`
Negative/illegal test for `movt` and `luti4` on `zt0`. It stresses malformed tuple syntax, bad qualifiers, wrong register kinds, missing `mul vl`, out-of-range indices/registers, stride mistakes, and incorrect operand counts, covering both parser and semantic legality. Study note: the explicit “incorrect stride” block is the clearest statement of legal LUT destination layouts.
