# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/entry_align.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/entry_align.s`
Purpose: alignment-sensitive test for `entry` instruction placement. Important symbols: `_nop.n`, label `l4`, `entry a5,16`, `_mov.n a4,a5`. Dependencies/integration: tests assembler transformations/alignment around Xtensa entry sequences. Risks/study: compare with misaligned variants to understand automatic fixups.
