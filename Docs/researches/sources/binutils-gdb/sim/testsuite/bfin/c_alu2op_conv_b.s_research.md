# Research: sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_b.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_conv_b.s`
Purpose: Generated conversion test for zero-extending `.B` byte extracts across many source registers. Key items: repeated `Rn = Rm.B (Z)` patterns and `CHECKREG` outputs. Integration role: converter instruction and operand-read coverage. Risks/study notes: matrix-style; easiest to read as systematic register-source permutations.
