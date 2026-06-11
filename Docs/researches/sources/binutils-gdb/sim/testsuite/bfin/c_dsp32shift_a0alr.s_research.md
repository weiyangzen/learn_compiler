# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_a0alr.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_a0alr.s`
**Purpose:** Tests accumulator `A0` shift family operations `ASHIFT`, `LSHIFT`, and `ROT` using shift counts in register low halves. **Symbols/config:** Loads `A0.L`/`A0.H` from GPRs, then performs `A0 = ASHIFT/LSHIFT/ROT A0 BY Rx.L`, materializing results via `A0.w`; covers counts `0, 1, 15, 31, -1, -16, -31, -32`. **Deps/integration:** Blackfin-specific accumulator shift regression using `ASTAT` reset and `CHECKREG`. **Risks/study notes:** Good study file for shift-count normalization and accumulator word packing; comments are stale in places, so rely on code and expected values, not the inline remarks.
