# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-2-local.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-2-local.s`
Local IFUNC alias plus both call and address-materialization from `bar`. It tests calling `__GI_foo` and forming its address with `adrp/add` when the alias is local. Integration role is checking IFUNC address relocations in addition to call relocations.
