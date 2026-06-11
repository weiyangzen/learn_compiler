# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd14.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd14.s`
Purpose: `@TLSGD` sequence including extra prefix bytes before `call __tls_get_addr`, with local `foo` definition. Integration role is pattern-matching/relaxation robustness test. Study note: noncanonical prefixes can change whether linker recognizes the sequence.
