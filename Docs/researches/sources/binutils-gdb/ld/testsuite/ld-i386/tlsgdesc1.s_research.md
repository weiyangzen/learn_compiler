# Research: sources/binutils-gdb/ld/testsuite/ld-i386/tlsgdesc1.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-i386/tlsgdesc1.s`
Purpose: direct `movl foo@tlsdesc(%ebx), %eax` then `call *foo@tlscall(%eax)`. It is the simplest TLSDESC access sequence.
