# Research: sources/bpf-next/include/soc/tegra/cpuidle.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/cpuidle.h`
This is a minimal config-gated declaration header for a Tegra cpuidle hook. The only symbol is `tegra_cpuidle_pcie_irqs_in_use()`, real under `CONFIG_ARM_TEGRA_CPUIDLE` and a no-op stub otherwise. Its integration role is to let PCIe-related code inform Tegra cpuidle logic about IRQ usage without forcing a hard dependency. Study note: this is a classic optional-platform hook; when reading callers, remember the function may compile away entirely.
