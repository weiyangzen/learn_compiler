# Research: sources/bpf-next/arch/arm/mach-tegra/sleep-tegra30.S

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/sleep-tegra30.S`
- Purpose: Tegra30/114/124 low-level suspend, hotplug, and LP1 resume assembly with broader PLL, EMC, PMC, and multi-SoC handling than the Tegra20 variant.
- Important symbols: `tegra30_hotplug_shutdown`, `tegra30_cpu_shutdown`, `tegra30_sleep_core_finish`, `tegra30_pm_secondary_cpu_suspend`, `tegra30_lp1_reset`, `tegra30_sdram_self_refresh`, and `tegra30_iram_start/end`.
- Dependencies/integration: generic PM selects these entry points via `pm-tegra30.c`; assembly uses chip-ID checks to switch between Tegra30, 114, and 124 EMC/PLL details.
- Risks/study notes: this is one of the most hardware-specific pieces in the subset; many branches depend on exact SoC IDs and EMC channel layout, so portability is low and debugging is difficult.
