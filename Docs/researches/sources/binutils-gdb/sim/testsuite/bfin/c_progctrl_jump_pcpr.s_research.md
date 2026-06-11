# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_jump_pcpr.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_jump_pcpr.s`
Program-control test for `JUMP ( PC + P2 )`. Like the call version, it uses self-modifying displacement in `P2` to walk a chain of labels and then branch to `END`. Integration role is PC-relative computed-jump correctness without return-state handling.
