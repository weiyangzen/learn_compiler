# Research: sources/bpf-next/arch/microblaze/lib/ashldi3.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/ashldi3.c`
Compiler-runtime helper for 64-bit left shift using `DWunion`. It depends on the endian-sensitive layout in `libgcc.h` and is exported for general kernel/module use.
