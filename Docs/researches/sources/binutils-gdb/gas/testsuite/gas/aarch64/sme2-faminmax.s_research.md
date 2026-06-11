# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-faminmax.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-faminmax.s`
Positive test for tuple `famax` and `famin` over `.h/.s/.d` pair and quad groups, plus explicit `.inst` encodings that should decode as invalid because `sz==00`. This file exercises both assembler acceptance and disassembler/decoder edge handling for SME2 floating-point extrema tuple instructions. Study note: the inserted `.inst` lines are important ABI/tooling coverage because they test decode legality independent of parser syntax.
