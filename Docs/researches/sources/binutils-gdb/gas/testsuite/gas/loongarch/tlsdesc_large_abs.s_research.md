# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/tlsdesc_large_abs.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/tlsdesc_large_abs.s`
Purpose: large absolute-address TLSDESC test. Important symbols/config: `%desc_hi20`, `%desc_lo12`, `%desc64_lo20`, `%desc64_hi12`, `ld.d`, `jirl`, and `la.tls.desc`. Dependencies/integration: covers 64-bit absolute descriptor addressing that needs four materialization steps. Risks/study notes: compare with the 32-bit abs and 64-bit PC-relative forms.
