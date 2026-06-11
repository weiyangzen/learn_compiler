# Research: sources/bpf-next/drivers/clk/clk-versaclock3.c

Source group: `group-001099-c1c0a7c5f8c3`
Grouped report: `Docs/researches/groups/group-001099-c1c0a7c5f8c3_research.md`

## `sources/bpf-next/drivers/clk/clk-versaclock3.c`
- Purpose: common-clock-framework I2C driver for Renesas VersaClock 3 parts, modeling the chip as `ref -> PFD mux/PFD -> PLL -> divider mux/divider -> output mux -> fixed-factor output`.
- Important symbols/configuration: register/bit macros for the 0x00-0x24 map; per-stage descriptors (`vc3_clk_data`, `vc3_pfd_data`, `vc3_pll_data`, `vc3_div_data`); variant config in `vc3_hw_cfg` (`pll2_vco`, `se2_clk_sel_msk`); divider lookup tables `div1_divs`, `div245_divs`, `div3_divs`; DT raw register preload via `renesas,settings`.
- Dependencies/integration: relies on `regmap`, `clk-provider`, `i2c`, DT match data (`renesas,5p35023` vs `renesas,5l35023`), and exports six clocks through `devm_of_clk_add_hw_provider`; most rate changes propagate upward via `CLK_SET_RATE_PARENT`.
- Risks: many `regmap_read()` calls ignore return codes in recalc/get-parent paths; most divider blocks are marked `CLK_DIVIDER_READ_ONLY`, so requested rates are constrained by hardware-programmed tables; the driver stores mutable per-device state in file-global arrays (`clk_pfd_mux`, `clk_pfd`, `clk_pll`, `clk_div_mux`, `clk_div`, `clk_mux`, `clk_out`), so multiple device instances would overwrite each other’s `regmap` and variant-specific data.
- Study notes: PLL2 is the only fractional PLL here (`div_frc` is 16-bit); PFD logic special-cases direct feed and dedicated divide-by-2 paths to satisfy the 50 MHz PLL-input limit; `VC3_SE2_MUX` is deliberately left with no bit mask until probe fills it from match data, which is a key per-variant quirk.
