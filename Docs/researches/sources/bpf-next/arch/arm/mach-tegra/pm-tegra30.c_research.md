# Research: sources/bpf-next/arch/arm/mach-tegra/pm-tegra30.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/pm-tegra30.c`
- Purpose: Tegra30/114/124-specific PM glue analogous to the Tegra20 variant.
- Important symbols: `tegra30_lp1_iram_hook()` and `tegra30_sleep_core_init()`.
- Dependencies/integration: hooks generic `pm.c` into `sleep-tegra30.S`.
- Risks/study notes: symbol naming is Tegra30-centric even though reused by newer SoCs.
