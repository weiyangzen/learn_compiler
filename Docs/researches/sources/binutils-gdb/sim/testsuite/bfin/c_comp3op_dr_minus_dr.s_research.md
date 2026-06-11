# Research: sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_minus_dr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_minus_dr.s`
Purpose: regression for 3-operand DREG subtraction across many source/destination patterns and chaining scenarios. Symbols/config: each block seeds eight registers, performs `Rdst = Ra - Rb`, and checks wraparound two’s-complement results. Dependencies/integration: validates arithmetic datapath and destination selection for comp3op subtraction. Risks/study notes: no flags are checked here, only data results; useful for separating ALU-result bugs from ASTAT bugs.
