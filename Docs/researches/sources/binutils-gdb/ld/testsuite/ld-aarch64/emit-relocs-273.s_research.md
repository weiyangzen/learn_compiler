# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-273.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-273.s`
Literal-load relocation fixture using `ldr xN, tempy*`. It exercises AArch64 literal relocation generation rather than data words or address-materialization sequences. Risk/study: literal loads create PC-relative relocations on separate literal entries.
