# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc_extreme.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc_extreme.s`
Purpose: Tests two-register TLSDESC macro form and fixed scratch-register choice. Important symbols/config: `la.tls.desc $a0,$ra,var` and `la.tls.desc $t0,$t1,var`. Integration/risk/study: comment says `$a0` and `$ra` are always used regardless of operands, so this catches expansion invariants.
