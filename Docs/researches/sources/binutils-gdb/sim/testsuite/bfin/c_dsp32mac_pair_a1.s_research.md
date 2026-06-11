# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1.s`
**Purpose:** Verifies paired MAC instructions whose named destination is `A1`, with `A0` updated in parallel but not the primary result sink. **Symbols/config:** Typical pattern is `Rn = (A1 op ...), A0 op ...`; `P1`-`P4` snapshot successive `A1.w` values. **Deps/integration:** Blackfin simulator test using the common macros and accumulator register model. **Risks/study notes:** Easier than `a1a0` files for tracking `A1` dataflow, since only one accumulator is explicitly written back to GPRs per instruction.
