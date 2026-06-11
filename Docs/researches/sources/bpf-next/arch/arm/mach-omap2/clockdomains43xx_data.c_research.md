# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomains43xx_data.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains43xx_data.c`
AM43xx clockdomain inventory using OMAP4-style partition/instance/offset addressing (`prcm_partition`, `cm_inst`, `clkdm_offs`) with `am43xx_clkdm_operations`. It is mostly static data plus a thin init wrapper calling `clkdm_register_platform_funcs`, `clkdm_register_clkdms`, and `clkdm_complete_init`. Risk: some domains have no `.flags`, and this matters because the common framework gates force-sleep/wakeup and idle-mode operations strictly on those bits.
