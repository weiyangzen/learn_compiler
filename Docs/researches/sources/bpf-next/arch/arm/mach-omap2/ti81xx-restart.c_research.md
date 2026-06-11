# Research: sources/bpf-next/arch/arm/mach-omap2/ti81xx-restart.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/ti81xx-restart.c`
Purpose: implement TI81xx reboot by asserting a cold-reset bit in PRM and spinning forever. Main symbol is `ti81xx_restart()`, depending on `omap2_prm_set_mod_reg_bits()` and SoC PRM offsets. Integration role: architecture restart callback for these SoCs. Risk/study: no timeout or fallback path; assumes reset always succeeds.
