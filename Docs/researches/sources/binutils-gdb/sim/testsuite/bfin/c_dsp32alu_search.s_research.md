# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_search.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_search.s`
- Purpose/integration: Tests `SEARCH` comparisons with `(GE)`, `(GT)`, `(LE)`, and `(LT)` by checking whether outputs receive `P0`’s seeded value `0x11234556` or preserve prior data. It validates conditional register-pair update semantics rather than numeric ALU arithmetic.
- Notables/risks/study notes: `P0` is the critical dependency; each `SEARCH` outcome is encoded as either copying that pointer value or leaving a register unchanged. This is a good file for understanding that some DSP32 ALU ops are conditional data-movement primitives, not pure math.
