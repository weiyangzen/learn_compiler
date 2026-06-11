# Research: sources/bpf-next/drivers/clk/clk-gpio.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-gpio.c`
- Purpose: GPIO-controlled gate/mux clocks and a separate “gated fixed clock” combining optional regulator control with optional GPIO control.
- Key symbols: `clk_gpio` and `clk_gated_fixed`; separate ops for sleeping vs non-sleeping GPIOs; `gpio_clk_driver_probe()` distinguishes `"gpio-mux-clock"` vs `"gpio-gate-clock"`; `clk_gated_fixed_probe()` registers a root fixed-rate clock.
- Integration: uses descriptor-based GPIO, optional regulator, OF/fwnode properties, and devm clock/provider helpers.
- Risks/study notes: mux mode hard-requires exactly 2 parents; `clk_register_gpio()` hardcodes parent-data indices 0/1; `gpiod_cansleep(clk->clk_gpio.gpiod)` on the optional fixed-clock GPIO path is worth checking because the GPIO may be absent.
