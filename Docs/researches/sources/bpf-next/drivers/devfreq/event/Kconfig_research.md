# Research: sources/bpf-next/drivers/devfreq/event/Kconfig

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/event/Kconfig`
- Kconfig entry point for event providers: `PM_DEVFREQ_EVENT` enables the framework conceptually for raw utilization/bandwidth/latency event sources used by governors or other subsystems.
- Provider options are SoC-specific modules: `DEVFREQ_EVENT_EXYNOS_NOCP`, `DEVFREQ_EVENT_EXYNOS_PPMU`, `DEVFREQ_EVENT_ROCKCHIP_DFI`; Exynos variants select `PM_OPP`, NoCP also selects `REGMAP_MMIO`.
- Study note: dependency surface is minimal and DT/platform-specific; this file defines what event backends can exist but not the core framework symbol itself.
