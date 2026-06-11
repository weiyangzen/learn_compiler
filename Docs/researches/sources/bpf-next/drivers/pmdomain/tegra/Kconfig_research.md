# Research: sources/bpf-next/drivers/pmdomain/tegra/Kconfig

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/tegra/Kconfig`
Purpose: Kconfig gate for Tegra BPMP-backed powergates. It is a `def_bool y` symbol that only exists when both `PM_GENERIC_DOMAINS` and `TEGRA_BPMP` are enabled, so the feature is effectively auto-selected rather than user-configured. Integration role: feeds `drivers/pmdomain/tegra/Makefile`.
