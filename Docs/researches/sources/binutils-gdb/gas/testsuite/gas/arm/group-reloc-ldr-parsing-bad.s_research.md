# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr-parsing-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr-parsing-bad.s`
Purpose: negative parsing test for LDR-style group relocations. Important symbols/config: unsupported `_nc` variants and bogus `#:foo:` on `ldr/str/ldrb/strb`. Dependencies: relocation-syntax parser. Integration role: validates rejection of nonexistent relocation names. Risks/study: concise.
