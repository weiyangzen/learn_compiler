# Research: sources/bpf-next/drivers/clk/at91/clk-i2s-mux.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-i2s-mux.c`
Purpose: 1-bit parent mux for I2S buses using the SFR `AT91_SFR_I2SCLKSEL` register. Important symbols are `struct clk_i2s_mux`, `clk_i2s_mux_get_parent()`, `clk_i2s_mux_set_parent()`, and `at91_clk_i2s_mux_register()`. Dependencies are `regmap`, SFR register definitions from `<soc/at91/atmel-sfr.h>`, and a caller that supplies exactly two parent names and a bus ID. Integration role is to switch each I2S instance between its peripheral clock and generated clock source, used in SAMA5D2 setup and DT glue. Risks/study notes: the hardware model is fixed to a single bit per bus, so correctness depends on callers validating `bus_id` and parent count.
