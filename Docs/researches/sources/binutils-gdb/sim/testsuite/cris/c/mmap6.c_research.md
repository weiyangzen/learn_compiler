# Research: sources/binutils-gdb/sim/testsuite/cris/c/mmap6.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap6.c`
Variant of `mmap5.c` that keeps the first anonymous mapping (`NO_MUNMAP`), disables `MAP_FIXED`, and asserts the second mapping must not reuse `b`. Role: check non-fixed address selection semantics when a requested address is already mapped; risk is tight coupling to `mmap5.c` macro contract.
