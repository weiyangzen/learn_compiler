# Research: sources/bpf-next/arch/microblaze/lib/ucmpdi2.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/lib/ucmpdi2.c`
Implements `__ucmpdi2`, a compiler helper for unsigned 64-bit compare, exported with `EXPORT_SYMBOL`. It returns `0` if `a < b`, `2` if `a > b`, and `1` if equal.

The function splits operands through `DWunion` from `libgcc.h` and compares high 32 bits first, then low 32 bits. Integration role is generic libgcc ABI support for 64-bit arithmetic on 32-bit MicroBlaze. Risk is low; the main study point is the non-boolean return convention, which callers must match.
