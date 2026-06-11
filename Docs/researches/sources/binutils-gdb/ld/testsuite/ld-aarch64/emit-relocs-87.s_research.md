# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-87.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-87.s`
Simple DTPREL `g1` slice emitter with `movk x21, #:dtprel_g1:v1`. It covers another DTPREL address-materialization chunk. Risk/study: no overflow sibling shown here because the chosen layout is already in range.
