# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_call_pr.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_call_pr.s`
Minimal `CALL ( P1 )`/`RTS` regression. `SUBR` sets `R1`, returns, and the code after `RTS` in the subroutine is deliberately dead. This is basic indirect-call coverage for pointer-register targets.
