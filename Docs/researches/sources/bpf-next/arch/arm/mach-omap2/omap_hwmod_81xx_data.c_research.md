# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_81xx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_81xx_data.c`
Purpose: TI81xx/DM81xx hwmod integration table, describing bus topology, clock control offsets, sysconfig layouts, and per-IP `omap_hwmod`/`omap_hwmod_ocp_if` objects for DM814x and DM816x. Important symbols are the `DM81XX_CM_*_CLKCTRL` offset macros, shared interconnect hwmods (`dm81xx_alwon_l3_slow_hwmod`, `dm81xx_l4_ls_hwmod`, `dm81xx_l4_hs_hwmod`), per-device classes/sysconfig blocks, and the final registration arrays `dm814x_hwmod_ocp_ifs` / `dm816x_hwmod_ocp_ifs` used by `dm814x_hwmod_init()` and `dm816x_hwmod_init()`. Dependencies are the hwmod core/classes from `omap_hwmod_common_data.h`, SoC PRCM headers, watchdog helpers, and platform data such as `omap_hsmmc_dev_attr`; this file feeds Linux’s legacy OMAP hwmod-based device discovery and clock/reset handling. Risks: the header comment explicitly says the data is incomplete and hand-maintained, some devices share a single `clkctrl_offs`, and multiple GPIO hwmods reuse the same clock-control offset, so mismatches between silicon/TRM and this table are the main audit target.
