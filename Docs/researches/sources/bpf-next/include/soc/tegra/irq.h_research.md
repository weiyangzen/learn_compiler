# Research: sources/bpf-next/include/soc/tegra/irq.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/irq.h`
This header provides one ARM/Tegra-specific IRQ helper: `tegra_pending_sgi()`. The function is only real when both `CONFIG_ARM` and `CONFIG_ARCH_TEGRA` are enabled; otherwise it returns `false`. Its role is to let Tegra low-level interrupt or power-management code cheaply query pending SGIs without infecting generic callers with arch ifdefs. Study note: because the stub is a clean false, callers must be tolerant of the helper becoming a compile-time no-op on nonmatching builds.
