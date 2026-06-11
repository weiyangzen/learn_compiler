# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global-addend-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global-addend-1.s`
C6x GOT relocation test using load syntax with addend: `*+B14($GOT(a)+4)`. It first loads the DSBT base, then accesses GOT entry for global object `a` plus offset. Integration is linker support for GOT relocations carrying explicit addends in memory operands. Study note: object `a` is in `.neardata`, aligning with TI small-data conventions.
