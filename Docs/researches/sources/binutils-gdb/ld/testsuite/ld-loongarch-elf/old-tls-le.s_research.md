# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/old-tls-le.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/old-tls-le.s`
Purpose: Regression test for the original TLS local-exec sequence after linker relax support was added. Important symbols/config: `.tbss` symbol `aa`, `%le_hi20/%le_lo12`, thread pointer register `$r2`. Integration/risk/study: ensures old LE code still links and stores through TP-relative address formation; there is no prologue/epilogue because only relocation semantics matter.
