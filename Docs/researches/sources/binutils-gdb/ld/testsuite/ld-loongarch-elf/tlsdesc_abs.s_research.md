# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc_abs.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tlsdesc_abs.s`
Purpose: Tests absolute TLSDESC macro expansion register conventions. Important symbols/config: TLS var `var`, two `la.tls.desc` invocations using `$a0` and `$t0`. Integration/risk/study: comment states expansion always uses `$a0`; this is about macro ABI, not target symbol variety.
