# Research: sources/bpf-next/arch/arm/mach-omap2/prm-regbits-24xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-24xx.h`
- Purpose: OMAP24xx-specific PRM bitfield definitions for reset, voltage, clockout, and wake dependency handling.
- Important symbols: `OMAP24XX_FORCESTATE_MASK`, `OMAP24XX_AUTOIDLE_MASK`, reset-source shifts like `OMAP24XX_EXTWMPU_RST_SHIFT`, and `OMAP2430_PM_WKDEP_MPU_EN_MDM_SHIFT`.
- Dependencies/integration: consumed by OMAP2 PRM logic (`prm2xxx.c`, `prm2xxx_3xxx.c`) for reset-source decoding and powerdomain control.
- Risks/study notes: bit naming is hardware-specific and occasionally diverges from later-family conventions; mixing with generic `OMAP_*` masks would be easy to get wrong.
