# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/allinsn.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/allinsn.s`
Purpose: near-exhaustive M32R instruction catalog with one small symbol/function per mnemonic. Important symbols/config: `.data` `foodata`, many globally named labels like `add`, `bc8`, `ld24`, `mvtc`, `trap`, etc., each holding a representative encoding form. Dependencies/integration: serves as a broad assembler opcode smoke test and likely source for disassembly comparison. Risks/study notes: function-per-instruction layout makes lookup easy but hides relationships; focus on operand-form coverage.
