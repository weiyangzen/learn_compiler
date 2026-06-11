# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m.s`
**Purpose:** Tests “mix/MUNOP” direct-register multiply forms where only one half of a register is updated at a time. **Symbols/config:** Sequences like `R4.L = ...`, `R5.L = ...` preserve the untouched halfword, so expected values validate partial-register writes and lane selection. **Deps/integration:** Important for simulator correctness around partial destination updates. **Risks/study notes:** Good file for ABI-relevant register liveness questions because high halves often remain old values.
