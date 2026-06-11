# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mode-change-error-1a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mode-change-error-1a.s`
Purpose: Caller-side negative test for illegal mode-changing branches. Important symbols/config: nomips16 `main`, two `j doit`. Integration/risk/study: paired with a MIPS16 callee to provoke linker diagnostics for ordinary jumps across ISA modes.
