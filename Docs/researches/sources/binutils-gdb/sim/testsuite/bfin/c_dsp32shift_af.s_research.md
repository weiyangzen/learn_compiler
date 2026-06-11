# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_af.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_af.s`
**Purpose:** Tests scalar register `ASHIFT` by register-low-half counts across positive and negative shifts. **Symbols/config:** Uses `Rn = ASHIFT Rm BY Rx.L`, covers small shifts, large shifts, and negative counts, and intentionally reuses result registers as later inputs. **Deps/integration:** Pure shift semantic regression, independent of accumulators. **Risks/study notes:** The negative-count blocks are the most informative for sign-extension behavior and count-range handling.
