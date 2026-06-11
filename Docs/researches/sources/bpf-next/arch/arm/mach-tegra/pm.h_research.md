# Research: sources/bpf-next/arch/arm/mach-tegra/pm.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/pm.h`
- Purpose: PM-private declarations shared across Tegra PM C files.
- Important symbols: `struct tegra_lp1_iram`; extern hooks `tegra_lp1_iram`, `tegra_sleep_core_finish`, `tegra_tear_down_cpu`; SoC-specific init prototypes.
- Dependencies/integration: used by `pm.c`, `pm-tegra20.c`, and `pm-tegra30.c`.
- Risks/study notes: mostly glue; actual behavior is defined in assembly and generic PM code.
