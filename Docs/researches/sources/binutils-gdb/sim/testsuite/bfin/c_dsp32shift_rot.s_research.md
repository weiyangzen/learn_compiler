# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_rot.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_rot.s`
Purpose: Broad scalar rotation test for `ROT`, covering positive, large positive, and negative counts, plus accumulator rotation. Important symbols: `ROT Rn BY Rm.L`, `ASTAT`/carry setup, accumulator `ROT A0 BY ...`, and edge counts like `31`, `-31`, `-32`. Dependencies/integration: validates the simulator’s rotate engine, including count normalization and carry/condition interactions indirectly through setup. Risks/study notes: expected outputs show count wrapping behavior; this file is one of the better references here for understanding how BFIN normalizes rotation counts.
