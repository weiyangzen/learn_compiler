# Research: sources/bpf-next/arch/arm/mach-tegra/tegra.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/tegra.c`
- Purpose: main Tegra DT machine descriptor and higher-level machine init flow.
- Important symbols: `tegra_uart_config` debug state; `tegra_init_early()` registers trusted foundations and reset handler; `tegra_dt_init_irq()`, `tegra_dt_init()`, `tegra_dt_init_late()`; DT match table for Tegra20/30/114/124.
- Dependencies/integration: wires together IO mapping, IRQ init, OF population, PM/reset groundwork, and optional cpufreq/cpuidle platform devices.
- Risks/study notes: several optional platform devices are registered by compatible-string checks and `psci_smp_available()`, so behavior changes materially with firmware/DT.
