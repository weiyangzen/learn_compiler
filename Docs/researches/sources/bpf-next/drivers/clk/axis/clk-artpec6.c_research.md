# Research: sources/bpf-next/drivers/clk/axis/clk-artpec6.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/axis/clk-artpec6.c`
Purpose: ARTPEC-6 clock controller initialization, split between early DT clock provider setup and later platform-driver registration for clocks that need optional parents or runtime state. Important symbols: global `clkdata`, `artpec6_clkctrl_drvdata`, static I2S clock name/index tables, `of_artpec6_clkctrl_setup()`, and `artpec6_clkctrl_probe()`. Dependencies: DT parent names such as `sys_refclk`, optional `i2s_refclk` / `frac_clk0/1`, direct MMIO via `of_iomap`, fixed-factor/fixed-rate/mux clock helpers, and `dt-bindings/clock/axis,artpec6-clkctrl.h`. Integration/risk/study notes: early setup seeds essential clocks and exposes a onecell provider, while probe fills in the remaining table entries; the global singleton `clkdata` means this code assumes a single controller instance, and `BUG_ON` on failed mapping makes early setup intolerant of resource issues.
