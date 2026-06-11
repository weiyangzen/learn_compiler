# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/got-hidden32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/got-hidden32.s`
32-bit SPARC PIC test for accessing hidden data via GOT-offset computation. Function `foo` computes GOT base, forms `%hi/%lo(var)`, loads the GOT entry from `[%l7+%g1]`, then loads the object value into `%i0`. Dependencies include hidden `var` defined elsewhere. Study note: because `var` is hidden, the linker may optimize relocation handling compared with default visibility.
