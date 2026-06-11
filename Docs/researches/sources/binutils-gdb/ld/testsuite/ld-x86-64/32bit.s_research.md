# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/32bit.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/32bit.s`
x86-64 testsuite file for 32-bit code using many `@GOTOFF` relocations to `.rodata` labels `.LC0`..`.LC33`. Function `foo` repeatedly does `leal .LCn@GOTOFF(%ecx), %eax`, exercising a large count of 32-bit GOT-offset relocations. Integration is linker handling of many local GOTOFF references in i386-like PIC code. Study note: the many constants are mainly there to create relocation volume.
