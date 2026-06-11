# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/ldx_stx.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldx_stx.s`
Purpose: positive coverage for 64-bit generic loads/stores and ASI variant. Important symbols/config: `ldx`, `ldxa`, `stx`, `stxa`, and `ldx/stx` with `%fsr`. Dependencies/integration: 64-bit memory op parsing plus special `%fsr` acceptance. Risks/study notes: `%fsr` reuse in 64-bit forms can regress separately from GPR loads.
