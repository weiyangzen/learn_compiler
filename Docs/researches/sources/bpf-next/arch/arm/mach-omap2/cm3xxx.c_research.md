# Research: sources/bpf-next/arch/arm/mach-omap2/cm3xxx.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm3xxx.c`
OMAP3 CM backend: adds sleep dependency programming (`CM_SLEEPDEP`), force sleep/wakeup/hwsup control, autodep orchestration during clock enable/disable, IDLEST splitting, and extensive OMAP3 CM context save/restore. It registers `omap3_clkdm_operations` and a smaller `cm_ll_data` that mainly provides address-splitting and ready polling, while raw clockdomain logic still reaches directly into CM registers. Risks: autodeps are deprecated but still essential here, `CLKDM_MISSING_IDLE_REPORTING` drives non-obvious special cases, and the large handcrafted save/restore block is maintenance-heavy and revision-sensitive.
