# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/discarded1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/discarded1.s`
x86-64 discarded-section/GOT relocation test. `_start` performs `divq x@GOTPCREL(%rip), %rax`, and data symbol `x` is defined in `.data`. Purpose is to see how relocations behave when sections or symbols may be discarded by the linker. Risk/study: `divq` with memory operand is just a carrier for a GOTPCREL relocation.
