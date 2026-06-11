# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_op.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_op.s`
Purpose: literal boundary test for immediate arithmetic/logical/PC-relative instructions. Important symbols/config: min/max-ish signed and unsigned immediates across `slti`, `addi.*`, `lu*`, `pcadd*`, `andi`/`ori`/`xori`. Dependencies/integration: pure range-validation coverage. Risks/study notes: useful as the canonical “legal endpoints” table for many LoongArch immediates.
