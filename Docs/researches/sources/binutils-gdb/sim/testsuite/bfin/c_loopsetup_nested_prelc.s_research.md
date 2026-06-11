# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_prelc.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_prelc.s`
Nested-loop regression using preloaded `LC0`/`LC1` values instead of immediate `LCx = Preg` assignments on every `LSETUP`. Important symbols are the explicit `LC0 = Rx` / `LC1 = Ry` writes preceding each loop pair. Integration role is proving loop setup consumes current loop counter register contents correctly; risk is counter reuse between phases.
