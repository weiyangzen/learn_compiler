# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/roundmode.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/roundmode.s`
- Purpose: Selector/rounding-mode relocation regression.
- Important symbols/configuration: Alternates `LR'foo-0x12345` with `RR'foo-0x12345`, then plain `L'`/`R'` forms.
- Dependencies/integration: Tests relocation-mode switching and comment-noted optimization of useless rounding-mode relocations.
- Risks/study notes: Important if the assembler canonicalizes equivalent selector pairs incorrectly.
