# Research: sources/binutils-gdb/ld/testsuite/ld-vxworks/plt-mips1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vxworks/plt-mips1.s`
Minimal MIPS VxWorks PLT/GOT access test: `lw $25,%call16(Foo)($28)`. Purpose is to ensure `%call16` relocation processing under VxWorks. Integration is purely relocation-based. Study note: `$25`/`$28` are the conventional call/GOT registers.
