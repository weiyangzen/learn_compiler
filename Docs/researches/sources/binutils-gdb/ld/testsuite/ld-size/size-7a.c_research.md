# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-7a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-7a.c`
Even smaller direct-address `@SIZE` test: it only checks `(long)&size_of_bar == 10`. Purpose is to verify that the size symbol can exist without any need to touch the underlying object. Integration depends on a companion definition of `bar`. Study note: this isolates relocation/value semantics from object runtime access.
