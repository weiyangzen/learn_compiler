# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_m.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_m.s`
**Purpose:** Covers `(M)`/MNOP dual-accumulator MAC forms with both `A1` and `A0` written back. **Symbols/config:** Early blocks explicitly swap operand order (`R0.L * R1.L`) to test mixed decode paths; results are observed through GPRs plus `P`/`SP`/`FP`. **Deps/integration:** One of the more integration-heavy MAC tests because it stresses both accumulators and modifier decoding together. **Risks/study notes:** Particularly useful for assembler/disassembler validation since operand ordering varies more than in sibling files.
