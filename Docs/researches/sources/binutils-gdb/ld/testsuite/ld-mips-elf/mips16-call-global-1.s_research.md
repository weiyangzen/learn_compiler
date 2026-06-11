# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-call-global-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-call-global-1.s`
Purpose: MIPS16 caller of one MIPS16 and one non-MIPS16 global function. Important symbols/config: `__start`, `jal x+8`, `jal y+8`, MIPS16 save/restore prologue. Integration/risk/study: tests global-call thunking and ISA-mode interop.
