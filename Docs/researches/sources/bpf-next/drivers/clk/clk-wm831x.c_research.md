# Research: sources/bpf-next/drivers/clk/clk-wm831x.c

Source group: `group-001099-c1c0a7c5f8c3`
Grouped report: `Docs/researches/groups/group-001099-c1c0a7c5f8c3_research.md`

## `sources/bpf-next/drivers/clk/clk-wm831x.c`
- Purpose: platform clock driver for the WM831x PMIC, exposing three logical clocks: a fixed 32.768 kHz crystal clock, an FLL clock, and a selectable `clkout`.
- Important symbols/configuration: `wm831x_clk` holds all three `clk_hw` objects; the FLL only supports the predefined AUTO-mode frequencies in `wm831x_fll_auto_rates[]`; `clkout` muxes between `"fll"` and `"xtal"` using `WM831X_CLOCK_CONTROL_1`.
- Dependencies/integration: tightly coupled to the WM831x MFD core through `wm831x_reg_read()`, `wm831x_set_bits()`, `wm831x_reg_unlock()`, and `wm831x_reg_lock()`; registered as a child `platform_driver`, not as a standalone bus driver.
- Risks: functionality is intentionally narrow: FLL rate programming is rejected unless the target is one of the AUTO-mode presets and the FLL is disabled; non-AUTO FLL configurations only generate an error and report zero rate; crystal enable state is sampled once at probe (`xtal_ena`) and treated as immutable.
- Study notes: `CLK_SET_RATE_GATE` on the FLL matches the hardware restriction that its rate cannot change while enabled; `clkout` enable/disable must unlock PMIC registers first, which is the main hardware-specific sequencing requirement in this file.
