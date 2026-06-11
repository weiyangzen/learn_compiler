# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-10.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-10.s`
Multi-section IFUNC test where `foo` both loads `ifunc` through GOT and calls it directly; data symbol `xxx` stores an address of `ifunc`. `ifunc` itself is not global. Integration role is verifying relocations and PLT/GOT handling for local IFUNC references from code and data. Risk/study: section splitting can affect linker relaxation and stub placement.
