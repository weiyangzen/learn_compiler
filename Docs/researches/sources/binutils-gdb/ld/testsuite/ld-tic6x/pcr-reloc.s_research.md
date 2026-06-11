# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/pcr-reloc.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcr-reloc.s`
C6x PC-relative relocation test using `$PCR_OFFSET`. It materializes offsets between labels `S0/S1` and `L1/L2/L0` via `mvk/mvkh/mvkl`, around `MVC PCE1` instructions that anchor PC meaning. Integration is linker computation of PC-relative addends across labels. Study note: the named labels make it a good reference for how `$PCR_OFFSET` pairs are constructed.
