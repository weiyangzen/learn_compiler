# Research: sources/bpf-next/drivers/clk/tegra/clk-id.h

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-id.h`
Defines the shared `enum clk_id` namespace for Tegra clocks across multiple SoCs. It is pure identifier metadata, but it is ABI-relevant because these IDs are used as stable indices for registration, lookup, or DT/provider wiring elsewhere in the Tegra clock stack. Study note: additions here affect cross-file clock tables and any code assuming `tegra_clk_max` bounds.
