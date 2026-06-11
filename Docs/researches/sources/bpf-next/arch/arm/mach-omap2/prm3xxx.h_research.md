# Research: sources/bpf-next/arch/arm/mach-omap2/prm3xxx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm3xxx.h`
- Purpose: OMAP3 PRM register map and OMAP3-specific PM/VC/VP offsets.
- Important symbols: global PRM registers (`OMAP3_PRM_IRQSTATUS_MPU_OFFSET`, `OMAP3_PRM_RSTCTRL_OFFSET`), VC/VP offsets, `OMAP3430_PM_PREPWSTST`, and MPU/IVA group-select registers.
- Dependencies/integration: used by OMAP3 PRM C code and sleep assembly for physical/virtual register references.
- Risks/study notes: file exposes both GR/CCR module-relative and absolute-style address macros; some consumers use only offsets, others use full addresses.
