# Research: sources/bpf-next/drivers/clk/clk-cdce706.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-cdce706.c`
- Purpose: TI CDCE706 I2C clock-synthesizer driver modeling one input mux, three PLLs, six dividers, and six clock outputs as CCF clocks.
- Important symbols/config: register macros map the chip datasheet layout; `struct cdce706_hw_data` stores per-clock cached state (`parent`, `div`, `mul`, `mux`); ops sets are split by functional block (`cdce706_clkin_ops`, `cdce706_pll_ops`, `cdce706_divider_ops`, `cdce706_clkout_ops`); `cdce706_probe()` initializes regmap, reconstructs hardware state from registers, registers the clock tree, and exports outputs through `of_clk_cdce_get()`.
- Dependencies/integration/risk/study notes: depends on regmap, I2C SMBus byte-data capability, and `rational_best_approximation()` for rate selection. Risks include stateful cached `mul/div/parent` values that must remain aligned with hardware writes, a likely suspicious `cdce706_clkout_set_parent()` register update using `CDCE706_CLKOUT_ENABLE_MASK` instead of the documented divider-select mask, and best-rate search in divider ops that may be expensive but bounded.
