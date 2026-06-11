# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_u.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1_u.s`
- Purpose/integration: Unsigned fraction / unsigned int high-half writeback regression via `(FU)`. It checks the unsigned path for `A1`-to-high-half extraction.
- Notables/risks/study notes: This file is valuable when diagnosing sign-extension bugs because the instruction shapes mostly mirror signed variants while expected highs change materially. The final mixed-mode and MNOP-style sections confirm accumulator visibility and mode routing, not just multiplication.
