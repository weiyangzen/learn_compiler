# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair.s`
**Purpose:** Baseline pair-form multiply test where one multiply produces two full-register destinations in parallel. **Symbols/config:** Uses syntax like `R1 = R0.L * R0.L, R0 = R0.L * R0.L` and later chains pair outputs into new pair multiplies. **Deps/integration:** Important simulator coverage for dual-destination non-accumulator DSP multiply forms. **Risks/study notes:** Pair writes magnify writeback-order bugs; overlapping source/destination usage in later blocks makes this a strong dependency test.
