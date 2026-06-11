# Research: sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_virt_prcm_set.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_virt_prcm_set.c`
Purpose: implements a virtual `virt_prcm_set` clock representing OMAP2xxx DVFS rate-set selection. Important symbols: globals `curr_prcm_set`, `rate_table`, `sys_ck_rate`, rate ops `omap2_determine_rate_to_table()` and `omap2_select_table_rate()`, DT init `omap2xxx_clkt_vps_init()`. Dependencies/integration: sits on top of PRCM tables rather than dynamically solving the whole clock tree; integrates with cpufreq via a registered clock alias `"cpufreq_ck"`. Risks/study notes: selection is based on MPU speed and xtal match, not a multidimensional optimization; this is legacy rate-set DVFS rather than modern OPP-first design.
