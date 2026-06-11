# Research: sources/binutils-gdb/sim/testsuite/mips/r6-branch.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/r6-branch.s`
- Purpose/config: MIPS R6 branch/control-flow test shared by 32-bit and 64-bit R6 targets. It validates branch conditions, compact branches, link-and-branch behavior, and PC-relative jump helpers.
- Key symbols/deps/integration/risks: depends on `testutils.inc` and `utils-r6.inc`; uses `GetPC` and local helpers `Lret`, `LJIALCRET` to verify link semantics by mutating `$ra`/`$10`. Several test blocks are commented out (`BLEC/BGTC/BLEUC/BGTUC`), so branch coverage is incomplete; forbidden-slot and delay semantics are tested elsewhere.
