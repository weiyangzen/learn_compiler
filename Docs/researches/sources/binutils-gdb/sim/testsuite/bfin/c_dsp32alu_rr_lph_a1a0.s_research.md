# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rr_lph_a1a0.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rr_lph_a1a0.s`
- Purpose/integration: Minimal accumulator test for `R? = A?.L + A?.H`, loading `A1` from `R1` and `A0` from `R0` and then writing repeated sums to multiple destinations. It validates accumulator low/high extraction and add-back into general registers.
- Notables/risks/study notes: The only real dependencies are accumulator moves (`A1 = R1`, `A0 = R0`) and the packed `L + H` destination form. Since all three result pairs are identical, this file is more about decode/write-repeat correctness than broad arithmetic coverage.
