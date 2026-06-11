# Research: sources/bpf-next/arch/arm/mach-tegra/sleep-tegra20.S

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/sleep-tegra20.S`
- Purpose: Tegra20 low-level hotplug and LP0/LP1/LP2 suspend-resume assembly, including IRAM-resident SDRAM self-refresh and PLL restore sequences.
- Important symbols: `tegra20_hotplug_shutdown`, `tegra20_cpu_shutdown`, `tegra20_sleep_core_finish`, `tegra20_tear_down_cpu`, `tegra20_lp1_reset`, `tegra20_sdram_self_refresh`, and IRAM markers `tegra20_iram_start/end`.
- Dependencies/integration: used by generic PM/hotplug code through function pointers and extern symbols; relies on `sleep.h`, `reset.h`, and Tegra MMIO constants.
- Risks/study notes: many sequences assume exact DRAM/PLL register semantics and execute with MMU off from IRAM; failures generally cannot recover.
