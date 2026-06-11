# Research: sources/bpf-next/arch/arm/mach-tegra/Makefile

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/Makefile`
- Purpose: link-time composition of Tegra machine support.
- Important symbols/config: always links IO/IRQ/PM/reset/sleep/tegra core objects; conditionally links SoC-specific PM helpers and SMP/hotplug objects.
- Dependencies/integration: separate assembly helpers (`reset-handler.o`, `sleep-tegra20.o`, `sleep-tegra30.o`, `sleep.o`) are foundational for suspend/hotplug paths.
- Risks/study notes: multiple SoC generations share some objects (`pm-tegra30.o` for Tegra30/114/124), so runtime chip-ID dispatch is important.
