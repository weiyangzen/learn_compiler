# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_sgn.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_sgn.s`
- Purpose/integration: Covers `SIGN(...) * ... + SIGN(...) * ...` forms that replicate the scalar result into both halves of the destination (`R4.H = R4.L = ...`). It validates sign-extraction and combined-product accumulation into a packed replicated result.
- Notables/risks/study notes: Important visible symbols are `SIGN(Rx.H)`/`SIGN(Rx.L)` and the mirrored `H = L =` destination pattern. Because results are duplicated into both halves, any half mismatch would be a strong indicator of lane writeback rather than arithmetic failure.
