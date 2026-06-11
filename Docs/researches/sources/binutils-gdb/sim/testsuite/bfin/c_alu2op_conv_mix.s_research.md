# Research: sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_mix.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_mix.s`
Purpose: Mixed conversion/negation/toggle regression combining `.B (X)`, `.L (X|Z)`, unary `-`, and `~`. Key items: chains of dependent assignments and `CHECKREG` states after each block. Integration role: checks interaction between conversion opcodes and ordinary unary ops. Risks/study notes: harder to localize than single-op tests because later values depend on earlier conversions.
