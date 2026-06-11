# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_t.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_t.s`
- Purpose/integration: Truncating `dr_a1` regression using `(T)`, writing truncated accumulator-derived values into destination high halves. It is the high-half counterpart to `dr_a0_t.s`.
- Notables/risks/study notes: This file is a good control against the rounded/saturated variants because many outputs are plain truncated intermediates. It also has both positive and negative/mixed-mode endings, so failures can distinguish arithmetic from extraction bugs.
