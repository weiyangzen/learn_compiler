# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-relax-compatible-check-new.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-relax-compatible-check-new.s`
Purpose: Compatibility test between new TLS LE sequence and old sequence in another object. Important symbols/config: TBSS symbol `new`, `main`, call to external `old`, `%le_hi20_r/%le_add_r/%le_lo12_r`. Integration/risk/study: validates mixed-object linking after TLS relax format changes.
