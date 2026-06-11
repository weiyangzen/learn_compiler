# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_rts.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_rts.s`
Manual `RETS`/`RTS` control-flow test. The main code seeds `RETS` with `SUBR`, `RTS` jumps there, and `SUBR` reseeds `RETS` to `STOP` before returning. Integration role is making sure `RTS` obeys the architectural return-address register rather than any hidden call stack.
