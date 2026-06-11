# Research: sources/binutils-gdb/ld/testsuite/ld-sh/vxworks2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks2.s`
Minimal VxWorks SH start symbol test with `_start: rts`. Purpose is likely a skeletal final link input for entry-point or format checks. There are no relocations beyond the start symbol itself. Study note: `.end _start` matters to assemblers/linkers that use it for entry metadata.
