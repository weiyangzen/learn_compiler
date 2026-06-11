# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0.s`
**Purpose:** Tests paired MAC instructions where visible result flow is centered on `A0` register-pair writes while `A1` is also updated. **Symbols/config:** Uses `A1 +=/-=/=` with parallel `Rn = (A0 ...)` forms and captures `A0.w`/`A1.w` through pointer registers. **Deps/integration:** Tied to Blackfin accumulator semantics and test harness macros. **Risks/study notes:** Coverage is broad across operand-half combinations, but each block is stateful, so a single bad operation can cascade through later `CHECKREG`s.
