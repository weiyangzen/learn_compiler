# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_m.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_m.s`
**Purpose:** Covers `(M)`/MNOP versions of A1-directed paired MAC instructions. **Symbols/config:** Alternates pure `Rn = (A1 ...)` forms with `(M)`-qualified ones; some later blocks use `R5 = A1` style readback to test plain accumulator transfer amid modified `A0` paths. **Deps/integration:** Part of the systematic opcode/variant sweep for `dsp32mac`. **Risks/study notes:** Simpler than `mix` files, but useful for understanding minimal `(M)` effects without added rounding variants.
