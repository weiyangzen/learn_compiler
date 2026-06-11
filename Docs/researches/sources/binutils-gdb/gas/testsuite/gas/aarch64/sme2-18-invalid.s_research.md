# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-18-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-18-invalid.s`
Negative tests for `bfvdot`/`fvdot`, including bad ZA target types, width mismatches, malformed tuple ranges, illegal `vgx4` usage for 2-register groups, and invalid lane indices. It is narrower than the general dot-product invalid files because these mnemonics only support a subset of grouped forms. Integration role is encoder-gating for vertical dot-product variants.
