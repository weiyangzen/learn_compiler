# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_dr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_dr.s`
Purpose: tests signed `CC` comparisons between data registers for equality, less-than, and less-or-equal, including positive/negative combinations and some `(IU)` checks. Symbols/config: repeated `CC = Rx op Ry`, `Rk = ASTAT`, and `CHECKREG` against raw flag words like `0x00001025`. Dependencies/integration: depends only on `testutils.inc`; it is a low-level regression for ASTAT encodings from DREG compares. Risks/study notes: mixes signed and unsigned forms in one file, so failures can indicate wrong compare mode selection or stale flag propagation.
