# Research: sources/bpf-next/arch/mips/include/asm/dec/machtype.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/machtype.h`
- Purpose: convenience machine-class predicates for DEC platforms.
- Important symbols/config: `TURBOCHANNEL` and `IOASIC` macros test `mips_machtype` against `MACH_*` enums.
- Dependencies/integration/risk: depends on `asm/bootinfo.h` providing `mips_machtype`. Integration is coarse feature gating; risk is that these are simple equality chains, so new machine types need explicit inclusion.
