# Research: sources/bpf-next/drivers/clk/tegra/Kconfig

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/Kconfig`
Defines three Tegra clock-related Kconfig symbols: always-on `CLK_TEGRA_BPMP` when `TEGRA_BPMP` is enabled, always-on `TEGRA_CLK_DFLL` for Tegra114/124/210 with `PM_OPP`, and a plain boolean `TEGRA124_CLK_EMC`. This file is pure build/configuration metadata controlling which Tegra clock backends and SoC features are compiled. Study note: the `def_bool y` entries make BPMP and DFLL clock support implicit for supported configs rather than user-selectable.
