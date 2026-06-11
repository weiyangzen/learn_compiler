# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/float_op.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/float_op.s`
Purpose: baseline LoongArch floating-point instruction coverage. Important symbols/config: scalar arithmetic, moves between GPR/FPR/FCSR/FCC, conversions, and rounding-mode-specific integer conversion families. Dependencies/integration: verifies FPU mnemonic parsing and register-class checking. Risks/study notes: this is the three-operand core that `4opt_op.s` extends.
