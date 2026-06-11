# Research: sources/binutils-gdb/gas/testsuite/gas/lm32/insn.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/lm32/insn.s`
Purpose: broad LM32 instruction-encoding smoke test with macro-generated operand permutations. Important symbols/config: macros `RegReg`, `RegImm`, `RegUImm`; branch/call forms; reloc helpers `hi()`/`lo()`; loads/stores and aliases like `mvi`, `mvhi`, `not`. Dependencies/integration: exercises register/immediate range handling, symbolic reloc syntax, and basic instruction families in one source. Risks/study notes: the macros are the main study hook because they intentionally hit boundary immediates (`-32768`, `32767`, `65535`) and register extremes.
