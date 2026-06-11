# Research: sources/bpf-next/arch/arm/mach-omap2/pm33xx-core.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/pm33xx-core.c`
Purpose: AM33xx/AM43xx PM core implementing suspend, cpuidle state parsing, SRAM callback plumbing, and platform-device registration for the separate `pm33xx` driver. Important symbols are the `am33xx_pm_platform_data` tables (`am33xx_ops`, `am43xx_ops`), suspend helpers (`am33xx_suspend`, `am43xx_suspend`), cpuidle parsing via `amx3_idle_init()`, and `amx3_common_pm_init()`. Dependencies include `cpu_suspend`, SCU control, wakeup M3 firmware protocol flags, DT `cpu-idle-states`, clockdomain/powerdomain APIs, and secure monitor hooks on HS AM43xx. Risks: platform capability is board-dependent (`enable_off_mode` warnings), several paths are intentionally blocked until external firmware/probe completes, and AM43xx resume includes a hardcoded “HACK” MMIO write to fix DPLL state.
