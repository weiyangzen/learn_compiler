# Research: sources/bpf-next/drivers/clk/tegra/clk-periph.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-periph.c`
Wraps Tegra mux, divider, and gate sub-blocks into a single composite-like peripheral clock without using the generic CCF composite helper. The file delegates each top-level clock op into the embedded mux/divider/gate ops after rebinding `hw->clk`, supports no-divider and no-gate variants, and restores context by replaying divider state then parent selection. Integration-wise this is the core constructor used by SoC-specific Tegra clock tables; visible risk is that `disable()`/`disable_unused()` do not call `__clk_hw_set_clk()` on the embedded gate hw before delegation, unlike the other delegated ops.
