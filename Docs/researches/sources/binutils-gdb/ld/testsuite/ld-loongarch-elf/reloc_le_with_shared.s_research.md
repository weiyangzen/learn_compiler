# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/reloc_le_with_shared.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/reloc_le_with_shared.s`
Purpose: Tests TLS local-exec macro use in a shared-object context. Important symbols/config: `.tdata` symbol `s`, `la.tls.le $r4, s`. Integration/risk/study: LE model is generally invalid for DSOs, so this is likely a negative/diagnostic testcase.
