# Research: sources/bpf-next/arch/mips/include/asm/mach-cobalt/mach-gt64120.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/mach-gt64120.h`
Purpose: alias header for the GT64111/GT64120 host bridge base. `GT64120_BASE` is defined as `CKSEG1ADDR(GT_DEF_BASE)`, letting generic GT64xxx code compile against Cobalt naming. Risks/study: this is a compatibility shim, not a full register map.
