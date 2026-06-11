# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expadj_h.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expadj_h.s`
Purpose: Tests `EXPADJ` when the source magnitude comes from high halves (`R?.H`) and the adjustment count from low halves. Important symbols: `EXPADJ( Rn.H , Rm.L )` and repeated count cases `8`, `9`, `10`, `12`, etc., with outputs concentrated in low-half result fields. Dependencies/integration: part of the DSP exponent-adjust family, likely used for normalization support in fixed-point workflows. Risks/study notes: behavior is not self-explanatory from the mnemonic; this file serves as a data-driven reference for how count inputs map to small integer outputs.
