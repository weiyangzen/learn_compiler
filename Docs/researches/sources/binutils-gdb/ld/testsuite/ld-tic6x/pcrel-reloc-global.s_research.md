# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-global.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-global.s`
C6x global PC-relative branch/addkpc relocation corpus. It references globals `s7a/s7b`, `s21a/s21b`, `s10a/s10b`, `s12a/s12b` through `addkpc`, `b`, `bdec`, and `bnop`, covering multiple displacement widths. Integration is branch-range relocation correctness. Risk/study: symbol naming indicates the displacement bit width under test.
