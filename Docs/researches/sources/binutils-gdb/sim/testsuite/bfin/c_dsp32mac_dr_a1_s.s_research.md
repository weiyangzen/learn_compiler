# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_s.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_s.s`
- Purpose/integration: High-half writeback with scaled signed-fraction rounding `(S2RND)`. It validates round-and-extract behavior on the `A1`/high-half path.
- Notables/risks/study notes: Several blocks purposely leave `A1` values propagating across “MNOP” style snapshots, so they test accumulator persistence as much as arithmetic. The mixed-mode ending is the strongest regression case because it combines `(M)` with rounded high-half extraction.
