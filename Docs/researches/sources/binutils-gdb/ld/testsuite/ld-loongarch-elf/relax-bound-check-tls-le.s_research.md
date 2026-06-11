# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-bound-check-tls-le.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-bound-check-tls-le.s`
Purpose: Boundary test for TLS LE relaxation when offsets exceed relaxable range. Important symbols/config: `.tbss` symbols `count1..count4`, mixed `%le_hi20_r` and `%le_hi20` sequences, TP `$r2`. Integration/risk/study: comments state offsets past `0x800` must not relax; the staged TBSS layout manufactures those offsets.
