# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/arm/vdup-thumb.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/arm/vdup-thumb.s`
Purpose: Thumb-state counterpart for a NEON `vdup` instruction. It verifies the instruction is accepted/rendered in Thumb mode.

Important symbols/configuration: `.thumb`, section `.vdups`, single `vdup.32 d0, r0`. No condition suffixes here.

Integration role: isolates mode-specific support differences from the broader ARM-state conditional test. Useful when the same mnemonic has different encoding availability across states.

Risks/study notes: minimal fixture; worth pairing mentally with `vdup-cond.s`.
