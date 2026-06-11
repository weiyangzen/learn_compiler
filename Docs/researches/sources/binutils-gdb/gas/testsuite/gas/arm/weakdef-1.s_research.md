# Research: sources/binutils-gdb/gas/testsuite/gas/arm/weakdef-1.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/weakdef-1.s`
Thumb weak-definition test with `Weak` declared both `.globl` and `.weak`, branching to `Strong`, and `Strong` referencing `Random` and back to `Weak`. It exercises symbol binding and function metadata (`.thumb_func`, `.type`, `.size`) rather than instruction diversity.
