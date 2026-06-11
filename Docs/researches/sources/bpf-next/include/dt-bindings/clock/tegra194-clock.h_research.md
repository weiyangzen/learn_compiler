# Research: sources/bpf-next/include/dt-bindings/clock/tegra194-clock.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra194-clock.h`
Purpose: flat DT clock ID list for Tegra194 without the richer per-item prose found in the Tegra186 header. Important symbols are `TEGRA194_CLK_*` constants spanning core SoC clocks, display/audio/peripheral clocks, NAFLL sources, PCIe/XUSB, PVA/DLA, CSI/SOR, and PLL-related outputs up to `TEGRA194_CLK_PLLE_HPS 326`. Dependencies/integration: kernel DT users and Tegra194 clock providers must treat the numeric map as a stable ABI. Risks/study notes: sparse numbering and mixed naming conventions (`GPU_PWR`, `CAN1_CORE`, `UTMIPLL_CLKOUT48`) imply this file tracks hardware/firmware contracts rather than a normalized model; review alias absence carefully because unlike Tegra186 this file mostly encodes one canonical spelling per ID.
