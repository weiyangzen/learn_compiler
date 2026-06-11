# Research: sources/binutils-gdb/gas/testsuite/gas/mips/r5900@isa-override-1.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900@isa-override-1.s`
ISA-override regression test: `foo` alternates `.set mips3`, `.set mips0`, and push/pop around `ld`, `or`, and `dli` to ensure temporary ISA changes do not leak; integration is option-stack correctness, with risk around directive scoping.
