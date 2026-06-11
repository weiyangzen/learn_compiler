# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_lbt.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_lbt.s`
Purpose: coverage for LBT/translated-ISA extension instructions. Important symbols/config: `movgr2scr`, `jiscr*`, x86-like ops (`x86add`, `x86rcr`, `x86mtflag`), ARM-like ops (`armadd.w`, `armmove`), and extra rotate/convert instructions. Dependencies/integration: verifies extension opcode namespaces and their mixed operand conventions. Risks/study notes: this file is mainly about the assembler knowing many non-core mnemonics with unusual semantics.
