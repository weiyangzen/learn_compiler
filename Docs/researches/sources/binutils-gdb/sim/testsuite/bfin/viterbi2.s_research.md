# Research: sources/binutils-gdb/sim/testsuite/bfin/viterbi2.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/viterbi2.s`
Substantial algorithmic kernel implementing a Viterbi decoder inner loop using `VIT_MAX`, `SIGN`, packed add/subtract, alternate APM buffers, and decision-history storage. It depends on careful memory layout (`APMFrom`, `APMTo`, `BranchStorage`, `DecisionHistory`) and loop hardware, and serves as a high-value integration test because it combines many DSP features into a deterministic final history trace.
