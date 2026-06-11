# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomains33xx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomains33xx_data.c`
Purpose: AM33xx powerdomain descriptions with AM33xx-specific register offsets and memory/logic mask fields. Important symbols are the domain structs for `gfx`, `rtc`, `wkup`, `per`, `mpu`, `cefuse`, plus `am33xx_powerdomains_init()` registering `am33xx_pwrdm_operations`. Dependencies include AM33xx PRM offset/mask headers and the generic powerdomain framework. Risks: these tables drive memory-bank control bit positions directly, so mask mistakes cause silent PM misprogramming; several domains advertise `PWRDM_HAS_LOWPOWERSTATECHANGE`, coupling them to backend support.
