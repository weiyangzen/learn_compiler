# Research: sources/bpf-next/arch/arm/mach-omap1/pm.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/pm.c`
Purpose: implements OMAP1 idle and suspend-to-RAM behavior, including register save/restore, SRAM suspend trampoline use, wakeup IRQ masking, and debugfs/sysfs interfaces. Important symbols: `omap1_pm_idle()`, `omap1_pm_suspend()`, `omap_pm_wakeup_setup()`, `enable_dyn_sleep`, `omap_sram_suspend`, `omap_pm_ops`, `sleep_while_idle` sysfs attribute. Dependencies/integration: depends on DMA activity checks, timer support, serial wake hooks, SRAM-copied assembly from `sleep.S`, many register-save macros from `pm.h`, and Linux suspend core. Risks/study notes: correctness depends on variant-specific save lists and timer availability; idle sleep is deliberately disabled unless both 32K timer and DM timer support exist. Wakeup masking is board/SoC-specific and conservative.
