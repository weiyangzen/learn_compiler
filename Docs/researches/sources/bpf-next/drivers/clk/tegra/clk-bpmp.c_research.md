# Research: sources/bpf-next/drivers/clk/tegra/clk-bpmp.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-bpmp.c`
Implements a CCF bridge to the Tegra BPMP firmware clock ABI: it probes firmware clock IDs, fetches name/parent/flag metadata, recursively registers clocks in parent-before-child order, and serves them via `of_clk_add_hw_provider()`. Important pieces are the MRQ message wrapper (`tegra_bpmp_clk_transfer()`), the per-clock proxy object (`struct tegra_bpmp_clk`), the firmware-derived ops selection matrix, and the lookup/registration pipeline (`tegra_bpmp_probe_clocks()`, `tegra_bpmp_register_clocks_one()`). Visible risks: BPMP firmware errors are collapsed to `-EINVAL`, losing detail, and clocks are registered with `devm_clk_hw_register()` but later “unregistered” manually with `clk_hw_unregister()`, which is a lifecycle mismatch worth checking.
