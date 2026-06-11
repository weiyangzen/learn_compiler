# Research: sources/bpf-next/tools/arch/x86/lib/inat.c

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/lib/inat.c`
- Thin implementation layer for instruction-attribute lookups against generated tables from `inat-tables.c`.
- Exposes the concrete table-walk logic used by the decoder: primary opcode lookup, last-prefix decoding, escape/group table resolution, and AVX/XOP table selection. Risk is mostly table-shape coupling: bounds checks exist for VEX/XOP map values, but correctness depends on the generator and `inat.h` agreeing on IDs and flag semantics.
