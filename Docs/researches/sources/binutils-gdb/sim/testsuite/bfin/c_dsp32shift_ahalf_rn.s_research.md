# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_rn.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_rn.s`
Purpose: Exercises non-saturating halfword `ASHIFT` with negative shift counts, i.e. arithmetic right shifts, on negative source data. Important symbols: counts are loaded by assigning negative immediates into `.L` fields (`-1`, `-15`, `-16`), and expectations show sign extension into `0xffff` patterns. Dependencies/integration: uses the same `testutils.inc` harness to validate right-shift sign propagation across low/high lane combinations. Risks/study notes: comments still describe counts as “positive” in places, so the code is clearer than the prose; boundary counts verify that large negative shifts collapse to all ones for negative inputs.
