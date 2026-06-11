# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsmark.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsmark.s`
PPC64 test with both marker-based and direct TOC-based TLS calls (`x@tlsgd`, `.LC0@tlsgd`, etc.), mixing global and local-dynamic sequences. Purpose is verifying linker matches marker relocs to the right call/access pattern.
