# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/tlsdesc_64.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/tlsdesc_64.s`
Purpose: 64-bit PC-relative TLSDESC sequence. Important symbols/config: `%desc_pc_hi20`, `%desc_pc_lo12`, `%desc_ld`, `%desc_call`, and `la.tls.desc` comment noting `pcalau12i + addi.d => pcaddi`. Dependencies/integration: validates descriptor relocation pieces and macro relaxation opportunity. Risks/study notes: the comment documents an intended optimization path.
