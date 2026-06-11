# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-tls-le.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-tls-le.s`
Purpose: Canonical TLS LE relaxation testcase. Important symbols/config: `.tbss` symbol `a`, `%le_hi20_r/%le_add_r/%le_lo12_r`, comments showing two instructions deleted and store retargeted to `$r2`. Integration/risk/study: the file documents the exact before/after transform that ld is expected to perform.
