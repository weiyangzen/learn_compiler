# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_float64.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_float64.s`
Purpose: LA64 floating-point superset coverage. Important symbols/config: same broad FP matrix as the 32-bit file plus conditional memory ops like `fldgt.*`, `fstle.*`. Dependencies/integration: verifies LA64-only FP load/store variants and shared FP parser logic. Risks/study notes: the extra memory-condition mnemonics are the unique part.
