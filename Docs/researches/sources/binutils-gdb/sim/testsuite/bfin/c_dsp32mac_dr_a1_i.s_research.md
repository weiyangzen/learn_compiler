# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_i.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_i.s`
- Purpose/integration: Signed-integer high-half writeback regression for the `dr_a1` family. It checks that integer-mode MAC results are correctly materialized into destination high halves.
- Notables/risks/study notes: The file includes both ordinary parenthesized writeback forms and bare `A1` snapshots (`R0.H = A1`) under `(IS)`, so it covers both computed and direct accumulator-to-half moves. The mixed-mode sections are the most interesting for side-effect timing.
