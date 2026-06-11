# Research: sources/binutils-gdb/gas/testsuite/gas/elf/ifunc-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/ifunc-1.s`
Purpose: ELF `STT_GNU_IFUNC` type transition test where `foo` is first emitted as a normal function with size, then retagged `%gnu_indirect_function`, while `__GI_foo` is set equal to it. Integration role: symbol type mutation and aliasing.
