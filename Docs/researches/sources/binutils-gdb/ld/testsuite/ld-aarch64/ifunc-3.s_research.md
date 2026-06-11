# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-3.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-3.s`
Protected alias variant: `__GI_foo` is global and `.protected`, aliased to IFUNC `foo`. `bar` calls `__GI_foo`. Integration role is checking protected-visibility semantics for IFUNC aliases. Study note: protected differs from hidden because symbol remains externally visible but binds locally.
