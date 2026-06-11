# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/ppc476-shared.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/ppc476-shared.s`
Places multiple `lis/addi x@ha/@l` pairs at large offsets and later a PC-relative LR-based computation to `x`, with `x` in `.bss`. Purpose is PPC476 shared-reloc range testing over large distances.
