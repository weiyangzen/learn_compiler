# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun4i-tcon-ch1.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun4i-tcon-ch1.c`
Implements a custom CCF clock for the Allwinner TCON channel-1 path, with two gate bits (`TCON_CH1_SCLK2_GATE_BIT`, `TCON_CH1_SCLK1_GATE_BIT`), a parent mux, a divider, and an extra half-rate bit. `struct tcon_ch1_clk` owns the MMIO register and spinlock; `tcon_ch1_setup()` binds it from DT via `CLK_OF_DECLARE`, requires exactly four parents, and registers a single provider clock with `CLK_SET_RATE_PARENT`. Visible risks: `tcon_ch1_get_parent()` masks with `reg &= reg >> TCON_CH1_SCLK2_MUX_MASK` instead of a constant mask, and `tcon_ch1_calc_divider()` stores loop variable `d` into a `bool half`, which collapses both `d=1` and `d=2` into “true”, making half-divider programming suspect.
