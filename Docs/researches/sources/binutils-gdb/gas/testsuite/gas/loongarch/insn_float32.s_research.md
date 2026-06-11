# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_float32.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_float32.s`
Purpose: comprehensive LA32 floating-point coverage, combining scalar, 4-operand, memory, and FCC-branch forms. Important symbols/config: basically `float_op.s` + `4opt_op.s` + `fld/fst` + `bceqz/bcnez`. Dependencies/integration: ensures LA32 builds expose the full intended FP syntax surface. Risks/study notes: study as a consolidation file rather than unique logic.
