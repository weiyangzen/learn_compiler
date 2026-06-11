# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_is.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_is.s`
**Purpose:** `(ISS2)` variant of direct-register multiply forms. **Symbols/config:** Mirrors `_i` closely but uses `(ISS2)` syntax; expected outputs again emphasize extreme signed values and mode-sensitive packing. **Deps/integration:** Pure regression for a distinct modifier encoding. **Risks/study notes:** Differential comparison against `_i` is the fastest way to understand what the simulator treats differently between these two modes.
