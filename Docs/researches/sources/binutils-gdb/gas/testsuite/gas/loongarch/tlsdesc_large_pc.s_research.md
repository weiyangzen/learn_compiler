# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/tlsdesc_large_pc.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/tlsdesc_large_pc.s`
Purpose: large PC-relative TLSDESC addressing sequence with explicit temp register. Important symbols/config: `%desc_pc_hi20`, `%desc_pc_lo12`, `%desc64_pc_lo20`, `%desc64_pc_hi12`, final `add.d`, and `la.tls.desc $a0,$ra,var`. Dependencies/integration: validates the large-model PC-relative descriptor path. Risks/study notes: the explicit scratch register in the macro call is the main edge.
