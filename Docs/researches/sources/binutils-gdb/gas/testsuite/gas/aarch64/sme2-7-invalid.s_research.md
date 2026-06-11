# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-7-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-7-invalid.s`
Negative test for `whilege` tuple-predicate generation. It injects wrong destination classes, invalid predicate numbers, non-`x` registers, missing `vlxN` multipliers, and bad immediate spellings so GAS should reject every line. Study note: the file makes clear that these forms require `pn8..pn15`, 64-bit scalar operands, and a literal `vlx2`/`vlx4`.
