# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_excpt.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_excpt.S`
Tests the explicit `EXCPT 2` instruction and exception dispatch to `XHANDLE`. The handler simply seeds `R0..R3`, so passing proves the exception trap route and return path. It is a compact supervisor-mode exception-control test.
