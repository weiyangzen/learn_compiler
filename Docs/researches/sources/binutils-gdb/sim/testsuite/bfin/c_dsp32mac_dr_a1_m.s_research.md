# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_m.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_m.s`
- Purpose/integration: Mix-mode-specific high-half writeback regression for `dr_a1`. It uses both explicit `A1 +=` style lines and “MNOP” high-half snapshots to cover mixed multiplication routing.
- Notables/risks/study notes: The file alternates between parenthesized accumulator expressions and raw `A1` exposure, so it checks both computation and accumulator visibility. Side-effect ordering is again the core risk, especially where `A0` is updated in the same instruction.
