# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-pseudo-unwind-asm.S

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-pseudo-unwind-asm.S`
Purpose: assembly half of a pseudo-register unwind test focused on `x19`. Important symbols: data `value_callee`/`value_caller`, functions `callee` and `caller`, label `break_here_asm`, and CFI directives describing frame and saved registers; dependencies are AArch64 assembler and DWARF CFI consumers. Integration/risk/study: it provides a known transition of callee-saved register state across frames; risk is complete dependence on correct CFI interpretation.
