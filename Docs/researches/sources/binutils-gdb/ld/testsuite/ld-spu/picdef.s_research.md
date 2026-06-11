# Research: sources/binutils-gdb/ld/testsuite/ld-spu/picdef.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-spu/picdef.s`
Support file defining absolute symbols `abscall = 0x1234` and `ext = 0x5678`. Purpose is to satisfy external references in `pic.s` without adding extra sections. Integration is symbol-only. Study note: absolute definitions are useful to separate relocation encoding from section placement.
