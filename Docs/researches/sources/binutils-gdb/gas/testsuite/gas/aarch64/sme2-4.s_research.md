# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4.s`
Main positive SME2 test for 16-bit tuple memory ops. It expands coverage beyond the SVE2.1 subset by including strided tuples like `{ z0.h, z8.h }` and `{ z0.h, z4.h, z8.h, z12.h }` for all four memory mnemonics, plus case-insensitive spellings and edge offsets; this feeds the SME2 tuple load/store encoder and parser. Risk/study: the dense repetition hides the key rules: legal tuple stride patterns, `pn8..pn15` usage, and `lsl #1` for register offsets.
