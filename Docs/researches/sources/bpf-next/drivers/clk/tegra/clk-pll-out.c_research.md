# Research: sources/bpf-next/drivers/clk/tegra/clk-pll-out.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-pll-out.c`
Implements PLL output gate/reset clocks controlled by enable and reset bits inside a shared register. `struct tegra_clk_pll_out` stores the MMIO register, bit indices, flags, and optional lock; ops simply toggle both enable and reset bits together and restore state based on CCF enable count. Integration role is a lightweight child clock exported from PLL blocks; study note is that this file handles state only, not rate derivation.
