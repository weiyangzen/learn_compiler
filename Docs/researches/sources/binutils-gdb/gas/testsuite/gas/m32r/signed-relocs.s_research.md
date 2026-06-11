# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/signed-relocs.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/signed-relocs.s`
Purpose: detailed signed relocation/modifier acceptance test, including case-insensitive special operands. Important symbols/config: `shigh`, `high`, `low`, uppercase variants, and loads/stores using `@( #low(...), r0 )`. Dependencies/integration: verifies expression modifiers, case folding, and signed splitting across arithmetic and memory forms. Risks/study notes: this is the best M32R file for studying modifier semantics.
