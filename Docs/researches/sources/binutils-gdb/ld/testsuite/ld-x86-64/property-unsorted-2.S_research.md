# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/property-unsorted-2.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/property-unsorted-2.S`
Purpose: emits both NO_COPY and STACK_SIZE in a single property note but in unsorted order. Integration role is checking linker normalization within one note payload. Risk/study note: unsorted properties may need reordering for ABI compliance.
