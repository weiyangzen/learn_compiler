# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_ld_preg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_ld_preg.s`
Purpose: frame-pointer-relative loads into pointer registers. Important symbols: repeated reset of `FP` to the same anchor, then groups of negative-offset loads into `P1`-`P5`, `SP`, and `FP` itself. Integration role: FP-relative counterpart of `c_ldstidxl_ld_preg.s`/`c_ldstii_ld_preg.s`, focused on pointer-register destinations. Risks/study notes: this mutates `FP` as data, so the explicit reload between groups is part of the test structure; all checked values are raw 32-bit payloads, not canonicalized addresses.
