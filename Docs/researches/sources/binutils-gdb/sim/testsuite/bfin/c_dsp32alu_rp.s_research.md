# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rp.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rp.s`
- Purpose/integration: Scalar 32-bit add regression for `Rn = Rx + Ry (NS)` and later saturated `(S)` chains. It is the scalar-add counterpart to `c_dsp32alu_rm.s`.
- Notables/risks/study notes: The final saturated blocks are important because multiple chained adds are expected to clamp cleanly at `0x7FFFFFFF` or `0x80000000`. Because every block fully reseeds registers, any failure is likely in arithmetic or saturation rather than hidden test-state leakage.
