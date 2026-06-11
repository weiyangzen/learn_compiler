# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-4b.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-4b.s`
Consumer of `obj1/obj2/obj3`: code materializes `obj1` with `%hi/%lo`; inline/data words reference `obj2/obj3`. Integration role is testing absolute relocations against external objects in non-PIC code/data. Risk: text and data reloc mixing.
