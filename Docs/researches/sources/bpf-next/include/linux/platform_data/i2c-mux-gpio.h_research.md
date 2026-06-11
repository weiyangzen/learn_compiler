# Research: sources/bpf-next/include/linux/platform_data/i2c-mux-gpio.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/i2c-mux-gpio.h`
- Platform-data for GPIO-driven I2C muxes.
- Important symbols: `I2C_MUX_GPIO_NO_IDLE` and `struct i2c_mux_gpio_platform_data` with parent adapter number, bus numbering base, GPIO bit patterns per channel, idle pattern, and settle delay.
- Integration role: lets the mux driver switch downstream buses by writing GPIO combinations.
- Risks/study notes: `values[]` and `n_values` define the mux truth table; ordering mistakes remap buses. The idle behavior is optional and encoded with a sentinel constant.
