# Research: sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_forward1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_forward1.s`
Forward branch-range producer. It branches to `L1` and `L2`, then emits a large block of `nop`s so the actual labels can be supplied in another object. Integration is forward displacement testing. Study note: split-file arrangement lets the linker determine final distance.
