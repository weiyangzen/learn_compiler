# Research: sources/bpf-next/arch/arm/mach-rockchip/pm.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rockchip/pm.c`
Provides RK3288 suspend setup: finds PMU/SGRF/GRF/syscon nodes, copies resume code into PMU SRAM, programs PMU power-mode registers, and installs `platform_suspend_ops`. Important symbols are `rk3288_slp_mode_set*()`, `rk3288_config_bootdata()`, and the `rockchip_pm_data` match table; risks are magic register programming, reliance on USB PHY SIDDQ state to decide oscillator shutdown, and `cpu_suspend()` failure paths that only log.
