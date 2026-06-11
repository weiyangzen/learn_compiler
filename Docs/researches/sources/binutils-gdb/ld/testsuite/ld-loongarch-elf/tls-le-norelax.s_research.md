# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-le-norelax.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/tls-le-norelax.s`
Purpose: TLS local-exec addend support test without relaxation focus. Important symbols/config: `.tdata` symbol `a`, addend `+ 0x8`, both 32-bit and 64-bit LE relocation pieces (`%le64_lo20/%le64_hi12`). Integration/risk/study: good reference for the full family of LE relocations carrying addends.
