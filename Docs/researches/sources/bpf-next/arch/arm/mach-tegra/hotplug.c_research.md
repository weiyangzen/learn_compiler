# Research: sources/bpf-next/arch/arm/mach-tegra/hotplug.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/hotplug.c`
- Purpose: Tegra CPU hotplug front-end that selects the proper low-level shutdown routine and implements generic `cpu_die`/`cpu_kill`.
- Important symbols: function pointer `tegra_hotplug_shutdown`; `tegra_cpu_kill()` waits for reset then gates the CPU clock; `tegra_cpu_die()` flushes cache and calls the selected shutdown routine; `tegra_hotplug_init()` chooses Tegra20 vs Tegra30-style handler by chip ID.
- Dependencies/integration: uses SoC helpers from `soc/tegra/*`, low-level assembly shutdown routines from `sleep*.S`, and is installed via `pure_initcall`.
- Risks/study notes: `tegra_cpu_die()` `BUG()`s if the shutdown routine returns; hotplug init silently leaves the function pointer unset on unsupported chip/config combinations.
