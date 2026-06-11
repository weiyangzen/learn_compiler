# Research: sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-2-i386.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-ifunc/ifunc-2-i386.s`
Purpose: global hidden alias `__GI_foo = foo`; `bar` calls it via PLT and reads its GOT slot. It tests both PLT and GOT behavior for glibc-style internal IFUNC aliases on i386 PIC.
