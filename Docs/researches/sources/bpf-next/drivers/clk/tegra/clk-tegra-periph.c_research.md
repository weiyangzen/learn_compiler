# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra-periph.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-periph.c`
- Purpose: defines the large catalog of Tegra peripheral clocks and the generic init path that registers mux/divider/gate variants from table data.
- Important symbols/configuration: hundreds of `CLK_SOURCE_*` offsets, many clock-construction macros (`MUX`, `MUX8`, `INT`, `UART`, `I2C`, `XUSB`, `AUDIO`, `NODIV`, `GATE`, `DIV8`), parent-name arrays plus optional hardware index maps, and initialization arrays `periph_clks`, `gate_clks`, `div_clks`, `pllp_out_clks`.
- Core behavior: `periph_clk_init()`, `gate_clk_init()`, and `div_clk_init()` walk their descriptor arrays, resolve DT IDs, compute bank data with `get_reg_bank()`, and register clocks through Tegra helper functions. `init_pllp()` registers `pll_p`, its exported outputs, special CPU/HSIO/XUSB gates, and related dividers.
- Dependencies/integration: central consumer of `clk.h` abstractions like `TEGRA_INIT_DATA_TABLE`, `tegra_clk_register_periph_data()`, `tegra_clk_register_periph_gate()`, `tegra_clk_register_divider()`, `tegra_clk_register_pll_out()`, and `periph_clk_enb_refcnt`.
- Risks: the file is heavily data-driven, so parent order and `_idx` mappings must match hardware encodings exactly; many clocks share gate numbers or parent names across SoC revisions; silent `continue` on missing DT IDs/banks can hide registration gaps.
- Study notes: most SoC-specific CAR files reuse this file by supplying the SoC’s `tegra_clk` presence table and `pll_p` parameters. This is the main peripheral-clock template layer.
