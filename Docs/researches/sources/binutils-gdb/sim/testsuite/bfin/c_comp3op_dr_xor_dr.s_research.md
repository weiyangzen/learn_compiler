# Research: sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_xor_dr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_dr_xor_dr.s`
Purpose: regression for 3-operand DREG `^` behavior, including self-xor zeroing and chained xor patterns. Symbols/config: blocks deliberately alternate between zero-producing self-ops and reuse of derived values to stress datapath stability. Dependencies/integration: completes the basic boolean comp3op set. Risks/study notes: xor chains are handy for detecting hidden writes or stale operands because toggling behavior is easy to reason about.
