# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vla-optimized-out.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-optimized-out.c`
Small VLA-on-stack test with `f1(int i)` marked `noinline` and optionally `ATTRIBUTE_NOCLONE` via included `attributes.h`. The inline asm in `main` preserves `i` in a less-optimizable way before calling `f1`, making it useful when testing optimized-out VLA bounds/locals. Dependencies are the attribute header and compile-time `NOCLONE`; risk is toolchain-dependent optimization behavior.
