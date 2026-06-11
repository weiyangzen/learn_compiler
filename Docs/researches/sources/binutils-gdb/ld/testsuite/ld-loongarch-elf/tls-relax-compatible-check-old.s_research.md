# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-relax-compatible-check-old.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-relax-compatible-check-old.s`
Purpose: Old-sequence half of the mixed TLS compatibility check. Important symbols/config: TBSS symbol `older`, function `old`, legacy `%le_hi20/%le_lo12` then `add.d $r2`. Integration/risk/study: intended to link with the previous file; compatibility, not runtime output, is the target.
