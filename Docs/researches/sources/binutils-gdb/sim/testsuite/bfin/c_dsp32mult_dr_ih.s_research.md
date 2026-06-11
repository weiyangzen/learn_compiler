# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_ih.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_ih.s`
**Purpose:** Tests direct-register multiply forms under `(IH)`. **Symbols/config:** Same source matrix as the base file, but each halfword multiply uses `(IH)` and expected values keep more varied mid-range results than `_i/_is`. **Deps/integration:** One branch of the simulator’s variant sweep for `dsp32mult`. **Risks/study notes:** Best read after the baseline file; it highlights how the `(IH)` result extraction path differs without changing operand selection.
