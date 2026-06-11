# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m.s`
**Purpose:** Covers MUNOP-style pair multiply forms with fewer full pair-chains and more isolated assignments. **Symbols/config:** Uses single pair results such as `R0 = R0.L * R0.L`, `R2 = R0.L * R1.H`, then later mixed-order pair operations. **Deps/integration:** Bridges the gap between direct-register partial updates and full pair destinations. **Risks/study notes:** Easier to debug than the full `pair.s` file because early blocks do not immediately cascade every result.
