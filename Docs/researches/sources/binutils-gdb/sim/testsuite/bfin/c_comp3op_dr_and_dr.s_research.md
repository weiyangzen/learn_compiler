# Research: sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_and_dr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_and_dr.s`
Purpose: exhaustive-ish regression for 3-operand DREG bitwise `&` combinations, including self-ops, one-against-many, and chained derived values. Symbols/config: repeated `imm32` initializations followed by blocks like `Rk = Rx & Ry`; all results are checked explicitly. Dependencies/integration: serves as a basic ALU truth-table suite for one comp3op family. Risks/study notes: later blocks intentionally feed previously computed results back into new `&` operations, so dataflow correctness matters as much as the boolean op.
