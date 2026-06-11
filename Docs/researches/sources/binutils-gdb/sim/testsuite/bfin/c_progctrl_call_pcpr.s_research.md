# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_call_pcpr.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_call_pcpr.s`
Tests `CALL ( PC + P2 )` as a computed relative-call mechanism. Each target rewrites `P2` to the next displacement and returns, creating a call chain that eventually reaches `END`. Integration role is program-control decode for PC-relative register-assisted calls; study note is that the short `JUMP.S` scaffolding prevents falling through unintended labels.
