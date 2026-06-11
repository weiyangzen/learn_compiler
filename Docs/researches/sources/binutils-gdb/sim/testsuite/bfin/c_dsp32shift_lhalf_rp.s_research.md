# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhalf_rp.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhalf_rp.s`
Purpose: Halfword logical right-shift test for positive data. Important symbols: same negative-count matrix as `lhalf_rn`, but expected results are ordinary zero-filled downsizing on positive inputs. Dependencies/integration: completes the halfword `LSHIFT` quadrants: positive/negative data crossed with left/right counts. Risks/study notes: because logical and arithmetic right shifts coincide for positive data, this file mainly checks encoding, count handling, and lane writeback rather than sign semantics.
