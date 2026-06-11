# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_is.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_is.s`
- Purpose/integration: Signed-integer scaled-by-two high-half writeback using `(ISS2)`. It validates the scaled/rounded integer path when results are extracted to destination high halves.
- Notables/risks/study notes: Saturation-heavy expectations dominate, so this file is best for checking mode semantics, not raw multiplier precision. The last two blocks show that direct `A1` reads and mixed-mode `A1` math must still obey the same high-half extraction rules.
