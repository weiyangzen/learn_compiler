# Research: sources/bpf-next/drivers/clk/tegra/clk-periph-fixed.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-periph-fixed.c`
Implements a peripheral clock that combines a standard Tegra enable/reset register bank with a fixed multiply/divide rate transform. `tegra_clk_register_periph_fixed()` resolves the register bank from the peripheral ID, stores `mul`/`div`, and registers ops that gate via `enb_set_reg`/`enb_clr_reg` and compute `parent_rate * mul / div`. Visible study point: `is_enabled()` treats reset-asserted peripherals as disabled, but `enable()` only sets the enable bit and never clears reset, so reset state must be managed elsewhere for the clock to become functionally active.
