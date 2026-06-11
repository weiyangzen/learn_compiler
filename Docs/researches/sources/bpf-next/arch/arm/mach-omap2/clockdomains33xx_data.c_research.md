# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomains33xx_data.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains33xx_data.c`
AM33xx clockdomain definitions built around `cm_inst` + `clkdm_offs` addressing rather than older `clktrctrl_mask`/`dep_bit` style. Each static `struct clockdomain` maps directly onto CM clockstate-control offsets from `cm33xx.h`; `am33xx_clockdomains_init()` registers `am33xx_clkdm_operations` and the table. Study note: almost every domain is `CLKDM_CAN_SWSUP`, which fits the AM33xx backend’s force-sleep/wakeup centric implementation.
