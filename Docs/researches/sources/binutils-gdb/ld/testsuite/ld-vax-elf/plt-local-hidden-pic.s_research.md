# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-hidden-pic.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-hidden-pic.s`
VAX PIC PLT/locality test centered on hidden function `foo_hidden`. It calls `foo_extern`, `foo_global`, `foo_local`, `foo_hidden`, and `foo_rehidden`, probing which references can stay local versus need PLT indirection under PIC. Integration depends on companion library definitions. Risk/study: hidden visibility should suppress some PLT use.
