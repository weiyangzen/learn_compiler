# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_t.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_t.s`
**Purpose:** Direct-register multiply coverage with `(T)`. **Symbols/config:** Same halfword matrix as the base file, with later mix-order cases and unsigned-mode commentary retained for contrast. **Deps/integration:** Another row in the mode sweep for the same instruction family. **Risks/study notes:** Good for checking that truncation/rounding behavior changes values without altering lane routing or dependency ordering.
