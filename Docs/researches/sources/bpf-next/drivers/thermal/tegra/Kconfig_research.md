# Research: sources/bpf-next/drivers/thermal/tegra/Kconfig

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/tegra/Kconfig`
- Purpose/integration: Top-level Tegra thermal menu declaring build options for SOCTHERM, BPMP thermal, and legacy Tegra30 tsensor support.
- Key points/risks/study: `TEGRA_SOCTHERM` is the key option for the files in this subset; `TEGRA_BPMP_THERMAL` depends on BPMP support, and `TEGRA30_TSENSOR` targets Tegra3x. This menu is architecture-gated by `ARCH_TEGRA || COMPILE_TEST`.
