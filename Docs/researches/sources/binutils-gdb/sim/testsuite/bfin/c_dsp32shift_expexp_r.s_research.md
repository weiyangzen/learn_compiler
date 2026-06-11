# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expexp_r.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expexp_r.s`
Purpose: Vector/full-register variant of exponent adjustment using `EXPADJ(...)(V)`. Important symbols: `EXPADJ( Rn , Rm.L ) (V)` and expected results that often broadcast or preserve paired exponent information across the register. Dependencies/integration: this is the packed/vector counterpart to `expadj_r`, validating a separate execution mode. Risks/study notes: because `(V)` output patterns are less intuitive than scalar `EXPADJ`, this file is best treated as authoritative expected data for simulator conformance.
