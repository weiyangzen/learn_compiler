# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-18b.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-18b.s`
Defines hidden global IFUNC `foo`, hidden alias `foo1 = foo`, and `bar` calling `foo1`. It is paired with `18a.s`. Integration role is checking that both code and data references to a hidden alias resolve correctly. Risk/study: alias visibility is the main variable.
