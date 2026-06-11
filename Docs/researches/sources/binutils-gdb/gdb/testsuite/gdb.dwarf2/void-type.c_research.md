# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/void-type.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/void-type.c`
This file provides a `void *` global (`var_ptr`) pointing at `var_a`, plus labeled asm anchors in `func` and `main`. Its role is to ensure GDB can reason about `void`-typed pointers and stop at stable locations despite an otherwise trivial program; the `memory` clobber in `func` is the only anti-optimization detail worth noting.
