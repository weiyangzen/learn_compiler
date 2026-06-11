# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop.s`
Comprehensive positive TMOP suite spanning `bftmopa`, `ftmopa`, `stmopa`, `sutmopa`, `ustmopa`, and `utmopa` with multiple element-width combinations. It exercises ZA bank ranges, tuple size/layout, broadcast source register ranges, and lane-index legality. This is the central positive parser/encoder test for TMOP forms; the main risk area is confusing similar mnemonics that share syntax but differ in width/sign rules.
