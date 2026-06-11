# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/4opt_op.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/4opt_op.s`
Purpose: LoongArch four-operand floating-point instruction coverage. Important symbols/config: fused multiply-add/sub families, full `fcmp.*` condition matrix for `.s` and `.d`, and `fsel`. Dependencies/integration: exercises FPU parser tables, condition-code mnemonics, and FCC operand syntax. Risks/study notes: the breadth is in compare condition aliases; operand order reversals (`$f2,$f1`) matter.
