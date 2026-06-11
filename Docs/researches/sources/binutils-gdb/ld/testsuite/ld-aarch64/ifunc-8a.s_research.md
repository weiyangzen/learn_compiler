# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-8a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-8a.s`
Caller-only file loading `foo` through the GOT from startup aliases, with `foo` defined elsewhere. Integration role is one half of a split-file IFUNC GOT test. Risk/study: no direct call here, only address materialization.
