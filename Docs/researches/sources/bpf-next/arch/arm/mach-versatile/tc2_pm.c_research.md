# Research: sources/bpf-next/arch/arm/mach-versatile/tc2_pm.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/tc2_pm.c`
- Purpose: MCPM platform power-management implementation for Versatile Express TC2 big.LITTLE systems.
- Important symbols: SCC/SPC register offsets, `tc2_pm_power_ops`, helpers for CPU/cluster powerup/down and cache disable, `tc2_pm_wait_for_powerdown()`, and `tc2_pm_init()` which initializes SCC/SPC/CCI and registers with MCPM.
- Dependencies/integration: uses `ve_spc_*` APIs, CCI control, MCPM registration/sync init, and reads cluster topology from SCC registers.
- Risks/study notes: powerdown waits check both reset state and WFI because either may happen first; boot CPU bounds are validated early and failures abort power-management install.
