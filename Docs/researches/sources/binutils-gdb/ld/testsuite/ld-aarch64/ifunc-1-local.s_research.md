# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-1-local.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-1-local.s`
Local-IFUNC alias test. Defines `foo` as `%gnu_indirect_function`, aliases `__GI_foo` locally, and calls that alias from `bar`. Integration role is checking local IFUNC call relocation handling without global symbol export. Risk/study: aliasing with `.set` is the interesting part.
