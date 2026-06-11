# Research: sources/bpf-next/arch/arm/mach-omap2/prm44xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm44xx.h`
- Purpose: OMAP44xx PRM register map, instance offsets, and key register offsets for the OMAP4 PRM block.
- Important symbols: `OMAP4430_PRM_BASE`, instance offsets, `OMAP4_PRM_IRQSTATUS_MPU_OFFSET`, `OMAP4_PRM_IO_PMCTRL_OFFSET`, voltage controller/proc offsets, and `OMAP4_RM_RSTST`.
- Dependencies/integration: used by `prm44xx.c`, `prminst44xx.c`, and low-level PM code.
- Risks/study notes: generated header exposes only OMAP4430 naming even though some consumers treat it as the generic OMAP4 family map.
