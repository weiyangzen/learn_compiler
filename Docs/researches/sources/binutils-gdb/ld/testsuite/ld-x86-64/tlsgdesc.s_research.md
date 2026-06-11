# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgdesc.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgdesc.s`
Purpose: mixed TLS corpus intentionally combining classic GD (`@tlsgd`) and TLSDESC (`@tlsdesc`) references to the same symbols before/after IE uses. Integration role is testing coexistence and transformation ordering between legacy and descriptor TLS models. Risk/study note: comments “gd first/desc first” show ordering is the whole point.
