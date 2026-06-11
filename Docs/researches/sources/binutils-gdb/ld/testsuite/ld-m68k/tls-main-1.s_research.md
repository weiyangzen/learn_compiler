# Research: sources/binutils-gdb/ld/testsuite/ld-m68k/tls-main-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-main-1.s`
Purpose: Main/start entry that references TLS IE symbol. Important symbols/config: dual symbols `main` and `_start`, GOTPC setup, `x@TLSIE(%a5)`. Integration/risk/study: likely tests executable-startup TLS relocation emission rather than function behavior.
