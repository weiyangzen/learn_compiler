# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhalf_ln.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhalf_ln.s`
Purpose: Halfword logical-left-shift regression for negative-looking halfword data with positive left counts. Important symbols: `LSHIFT` over `.L/.H` lanes and count boundaries `0/1/15/16`, with source/destination permutations mirroring the `ASHIFT` halfword suite. Dependencies/integration: validates that halfword `LSHIFT` shares wiring with `ASHIFT` but differs only in logical semantics where sign matters. Risks/study notes: some expectations match `ASHIFT` for left shifts, so the most informative cases are those that hit sign bits or zero out lanes.
