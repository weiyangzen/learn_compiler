# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/frame_pc.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/frame_pc.s`
Purpose: tests CFI frame-state tracking around a simple prologue/epilogue. Important symbols/config: `_start`, `.cfi_def_cfa_offset`, `.cfi_offset 22, -8`, `.cfi_def_cfa 22, 0`, `.cfi_restore 22`, `.cfi_def_cfa_register 3`. Dependencies/integration: ties emitted code to unwind state changes for `$fp`/`$sp`/`$ra`-style frame logic. Risks/study notes: line-to-line CFI sequencing matters more than the arithmetic instructions.
