# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rm.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rm.s`
- Purpose/integration: Full-register subtract coverage for `Rn = Rx - Ry (NS)` followed by saturated `(S)` sequences, operating on 32-bit registers rather than halves. It anchors the baseline non-parallel DSP32 ALU subtract behavior.
- Notables/risks/study notes: The last two blocks are the most architecturally significant because they switch to `(S)` and expect canonical saturation outputs like `0x7FFFFFFF` and `0x80000000`. This file also makes a good study contrast against `rmm`/`rmp`/`rpm`/`rpp`, which test parallel halfword forms instead of scalar 32-bit arithmetic.
