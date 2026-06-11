# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/pie-bind-locally-b.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pie-bind-locally-b.s`
Data-side PIE local-binding fixture storing `_start` in object `q`. It combines with the previous file to test local binding for code and data references to the executable’s own entry. Risk/study: `.data.rel` placement indicates a dynamic-relocation candidate.
