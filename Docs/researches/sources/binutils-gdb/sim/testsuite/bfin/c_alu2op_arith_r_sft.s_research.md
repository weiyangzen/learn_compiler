# Research: sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_arith_r_sft.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_arith_r_sft.s`
Purpose: Generated-style regression for arithmetic right shifts with variable counts including negative/edge counts. Key items: many `imm32` setup blocks, `Rn >>>= Rm`, and `CHECKREG` outputs. Integration role: wide combinational coverage of scalar arithmetic shift behavior. Risks/study notes: naming and the large input matrix suggest auto-generated origin; useful for breadth, less so for conceptual clarity.
