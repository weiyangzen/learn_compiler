# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_a1a0.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_a1a0.s`
- Purpose/integration: Broad accumulator-pair MAC regression for `A1` and `A0`, using many source-half combinations and `+=`/`-=` forms under the default signed-fraction mode. It is a core MAC conformance test for Blackfin’s dual accumulators.
- Notables/risks/study notes: Key symbols are `A1 = ... , A0 = ...`, `A1 += ...`, `A0 += ...`, and later subtraction forms; every block snapshots results via `A?.w` into GPRs. Risks are accumulator lifetime and mode defaults: the file assumes the simulator’s baseline multiplication mode matches the comment’s “signed fraction : left”.
