# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-311.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-311.s`
Mixed page-relative relocation emitter including `adrp :got:gempy`. It combines ordinary `adrp tempy*` with GOT-page addressing. Integration role is coverage of `R_AARCH64_ADR_GOT_PAGE` alongside normal page relocs. Risk/study: local vs GOT symbol treatment can differ during GC and relaxation.
