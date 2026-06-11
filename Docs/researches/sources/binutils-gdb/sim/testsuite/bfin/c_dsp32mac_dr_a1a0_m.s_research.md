# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1a0_m.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1a0_m.s`
**Purpose:** Verifies `dsp32mac` direct-register forms that update both `A1` and `A0`, then spill accumulator words into data and pointer registers, specifically with the `(M)` modifier. **Symbols/config:** Resets `A1`, `A0`, `ASTAT`; uses paired forms like `R6.H = (A1 += ...)(M), R6.L = (A0 = ...)`, and snapshots `A*.w` through `P1`-`P5`/`FP`. **Deps/integration:** Blackfin-only simulator test using `testutils.inc` macros `start`, `CHECKREG`, `pass`. **Risks/study notes:** Long dependency chains make failures hard to localize; useful for studying halfword selection, dual-accumulator writeback ordering, and modifier interaction.
