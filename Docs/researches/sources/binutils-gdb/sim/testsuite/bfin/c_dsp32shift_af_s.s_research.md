# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_af_s.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_af_s.s`
**Purpose:** Saturating variant of the scalar `ASHIFT` tests using `(S)`. **Symbols/config:** Replays the same register/count matrix as `c_dsp32shift_af.s`, but qualifying many operations with `(S)` and expecting saturation to `0x7FFFFFFF` on left shifts. **Deps/integration:** Blackfin shift-mode regression under the shared harness. **Risks/study notes:** Best compared line-for-line with the non-`(S)` file; the structure is intentionally identical so only the shift mode should explain value changes.
