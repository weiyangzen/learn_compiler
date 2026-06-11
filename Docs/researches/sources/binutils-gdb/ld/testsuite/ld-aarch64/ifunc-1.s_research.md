# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-1.s`
Global/hidden alias version of the previous IFUNC test. `__GI_foo` is global and hidden, aliased to IFUNC `foo`, and called by `bar`. Integration role is resolving hidden aliases to IFUNC symbols correctly. Study note: hidden alias visibility affects PLT/GOT usage.
