# Research: sources/bpf-next/arch/arm/mach-tegra/pm-tegra20.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/pm-tegra20.c`
- Purpose: Tegra20-specific glue that points generic PM code at Tegra20 IRAM code and sleep-finish routine.
- Important symbols: `tegra20_lp1_iram_hook()` populates `tegra_lp1_iram.start_addr/end_addr`; `tegra20_sleep_core_init()` assigns `tegra_sleep_core_finish`.
- Dependencies/integration: only used under `CONFIG_PM_SLEEP` and called by generic `pm.c`.
- Risks/study notes: correctness depends on assembly symbols from `sleep-tegra20.S`.
