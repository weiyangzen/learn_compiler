# Research: sources/bpf-next/arch/arm/mach-omap2/sleep34xx.S

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sleep34xx.S`
- Purpose: OMAP3 suspend/resume assembly, covering non-OFF and OFF flows, SDRC self-refresh handling, L1/L2/cache coherency transitions, secure monitor calls, and silicon-specific restore fixes.
- Important symbols: `omap34xx_cpu_suspend`, `omap3_do_wfi`, `omap3_restore_es3`, `omap3_restore_3630`, `omap3_restore`, `es3_sdrc_fix`, and `enable_omap3630_toggle_l2_on_restore`.
- Dependencies/integration: depends on PRM/CM/SDRC/control register maps, SRAM entrypoints, secure monitor services, and scratchpad/SAR conventions.
- Risks/study notes: this is highly silicon- and security-state-dependent. Paths branch on previous powerstate, HS/GP behavior, and 3630-specific L2 handling. The file is explicitly forced to ARM mode for firmware interop.
