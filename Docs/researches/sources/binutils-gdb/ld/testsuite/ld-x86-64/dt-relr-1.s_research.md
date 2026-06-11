# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/dt-relr-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dt-relr-1.s`
x86-64 DT_RELR-related relocation test. It has a call to `func1@PLT`, a GOTPCREL reference to `__ehdr_start`, and two writable sections `.bar` and `.foo` each containing pointers to `data1` and `__ehdr_start`. Integration checks relative relocation packing and treatment of special symbols like `__ehdr_start`. Study note: multiple writable sections create candidate RELR runs.
