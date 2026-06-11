# Research: sources/binutils-gdb/sim/testsuite/bfin/cmpacc.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cmpacc.s`
This is an older/manual accumulator compare regression. It constructs `A0`/`A1` by writing `X` and `W` halves directly, performs `A0==A1`, `A0<A1`, and `A0<=A1`, and validates the resulting `ASTAT` images with `DBGA`. Integration role: flag semantics for accumulator compares without the macro abstraction used in `cc-alu.S`.
