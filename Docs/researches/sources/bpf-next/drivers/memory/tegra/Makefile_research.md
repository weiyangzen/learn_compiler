# Research: sources/bpf-next/drivers/memory/tegra/Makefile

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/tegra/Makefile`
Purpose: build composition for Tegra MC and EMC sources.

Important symbols/configuration:
- `tegra-mc-y := mc.o` plus SoC fragments (`tegra20.o`, `tegra30.o`, `tegra114.o`, `tegra124.o`, `tegra186.o`, `tegra194.o`, `tegra234.o`, `tegra264.o`) based on `CONFIG_ARCH_TEGRA_*`.
- EMC objects are compiled separately (`tegra20-emc.o`, `tegra30-emc.o`, `tegra124-emc.o`, `tegra210-emc.o`, `tegra186-emc.o`).
- `tegra210-emc-y` is a composite object from core plus configuration data.

Dependencies/integration:
- Mirrors Kconfig and makes the MC core a shared object with SoC-specific data/ops linked in.

Risks:
- Same source file reused across SoCs (`tegra124.o` for Tegra132, `tegra186.o` for newer SoCs) means SoC match tables and data structures do most of the specialization.

Study notes:
- Useful for locating where “generic” behavior stops and SoC tables begin.
