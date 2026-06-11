# Research: sources/bpf-next/arch/arm/mach-exynos/suspend.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/suspend.c`
- Purpose: full system suspend/resume implementation for Exynos, including PMU wake-IRQ domain, SoC-specific suspend hooks, and platform suspend ops registration.
- Important symbols: `struct exynos_pm_data`, `exynos_pmu_irq_init()`, `exynos_suspend_enter()`, `exynos_pm_prepare()/resume()`, SoC variants `exynos3250_pm_data`, `exynos5420_pm_data`, `exynos_pm_init()`.
- Dependencies/integration/risk: depends on PMU DT node marked as interrupt-controller, regulator suspend helpers, firmware suspend ops, MCPM for 5420, and secure SMC register writes; wake-mask programming and sysram state save/restore are high-risk resume correctness points.
