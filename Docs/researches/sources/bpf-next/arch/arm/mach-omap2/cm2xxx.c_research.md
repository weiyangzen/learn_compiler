# Research: sources/bpf-next/arch/arm/mach-omap2/cm2xxx.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm2xxx.c`
OMAP2 CM backend implementation: provides DPLL autoidle helpers, module-ready polling, clockdomain hwsup toggles via `CM_CLKSTCTRL`, and the `omap2_clkdm_operations` vtable. It depends on raw OMAP2 CM accessors from `cm2xxx_3xxx.h`, PRM definitions, and the generic `cm_register()` interface. Risks: `omap2xxx_cm_set_dpll_disable_autoidle()` and `omap2xxx_cm_set_dpll_auto_low_power_stop()` appear semantically reversed relative to the values they write, and the backend only covers wake dependencies plus force sleep/wakeup, reflecting OMAP2 hardware limits.
