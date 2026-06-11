# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_i.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_i.s`
**Purpose:** `(IS)` variant of the dual-accumulator `pair_a1a0` tests. **Symbols/config:** Companion `A0` destinations are marked `(IS)` while `A1` results are captured into normal GPRs; later sections mix `(M)` with `(IS)` and plain `A1` readbacks. **Deps/integration:** Simulator regression for a specific dual-write instruction form. **Risks/study notes:** Best used as a differential test against the base file because the instruction shapes are nearly identical.
