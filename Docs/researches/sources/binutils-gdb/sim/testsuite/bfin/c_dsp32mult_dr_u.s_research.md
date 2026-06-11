# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_u.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_u.s`
**Purpose:** Direct-register multiply tests with `(FU)`. **Symbols/config:** Uses the same low/high halfword combinations as the baseline and keeps the later mixed-order stress cases. **Deps/integration:** Mode-specific regression under the common test harness. **Risks/study notes:** Because the structure matches the baseline closely, it is a clean differential target when validating unsigned/fractional handling.
