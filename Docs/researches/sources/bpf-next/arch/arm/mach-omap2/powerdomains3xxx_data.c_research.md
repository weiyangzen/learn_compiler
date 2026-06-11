# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomains3xxx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomains3xxx_data.c`
Purpose: large OMAP3/TI81xx powerdomain data file with revision-specific registration tables and a custom TI81xx pwrdm backend. Important symbols include the many domain structs for OMAP3430, AM35x, TI814x, and TI816x; registration arrays split by silicon revision; TI81xx backend helpers like `ti81xx_pwrdm_set_next_pwrst()` and `ti81xx_pwrdm_wait_transition()`; and `omap3xxx_powerdomains_init()`. Dependencies are extensive PRM/CM headers, SoC revision checks, and the generic framework. Risks: revision branching is dense, domain availability differs across silicon, and TI81xx GFX uses special register-offset handling that is easy to regress.
