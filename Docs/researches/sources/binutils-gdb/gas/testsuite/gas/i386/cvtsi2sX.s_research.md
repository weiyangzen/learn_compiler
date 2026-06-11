# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cvtsi2sX.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cvtsi2sX.s`
Purpose: Intel-syntax test for scalar integer-to-float conversion instructions using memory operands, including unsigned AVX512 forms. It covers legacy `cvtsi2sd/ss`, VEX `vcvtsi2sd/ss`, high register numbers like `xmm31`, and `vcvtusi2sd/ss`, stressing width and register-class parsing. Integration role is operand-size disambiguation for `[rax]` without explicit pointer qualifiers.
