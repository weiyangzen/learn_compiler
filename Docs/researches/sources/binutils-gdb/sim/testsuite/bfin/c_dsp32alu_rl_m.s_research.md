# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_m.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_m.s`
- Purpose/integration: Verifies low-half subtract forms `R?.L = ... (NS)` and later saturating `(S)` variants, mixing low and high source halves (`R0.L - R1.H`, `R0.H - R2.L`, etc.). Its role is to prove the simulator decodes half-selection and saturation mode correctly for low-half writes.
- Notables/risks/study notes: Important symbols are the `(NS)` and `(S)` suffixes and the destination-low-half writeback pattern; only selected halves should change. The later saturating sequences are the higher-risk area because they combine saturation with already-mutated registers and cross-half sourcing.
