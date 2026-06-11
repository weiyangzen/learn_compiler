# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-4a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-4a.c`
Driver checking `@SIZE` values for ordinary globals `bar[10]` and `foo[20]` through two accessor functions each. Purpose is verifying both global and static references to the same `@SIZE` alias value. Integration depends on companion functions `bar_size1/2` and `foo_size1/2`. Study note: identical values returned through global and static pointers test section-relocation consistency.
