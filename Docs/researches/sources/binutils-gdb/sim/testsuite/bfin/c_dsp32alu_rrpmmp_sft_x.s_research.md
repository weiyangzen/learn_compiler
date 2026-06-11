# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpmmp_sft_x.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpmmp_sft_x.s`
- Purpose/integration: Extends the shifted `rrpmmp` coverage with explicit carry-out annotations `CO` alongside `ASR`/`ASL`. It is essentially a stress test for the richest combined form visible in this subset.
- Notables/risks/study notes: The architecture risk here is modifier stacking order: the simulator must honor packed arithmetic, carry generation, and shifting in the correct sequence. Because `ASTAT` is reset at start, the file assumes fully deterministic status creation from each instruction line.
