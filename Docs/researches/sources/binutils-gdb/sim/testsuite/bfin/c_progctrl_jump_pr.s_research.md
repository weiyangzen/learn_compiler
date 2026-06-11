# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_jump_pr.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_jump_pr.s`
Indirect jump regression across several pointer registers (`P1`, `P2`, `FP`, `P4`, `P5`). Dead instructions after jumps make it clear whether control transferred correctly. This is basic decode/execute coverage for `JUMP ( Preg )`.
