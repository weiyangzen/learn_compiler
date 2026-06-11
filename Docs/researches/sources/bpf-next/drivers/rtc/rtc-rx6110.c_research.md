# Research: sources/bpf-next/drivers/rtc/rtc-rx6110.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rx6110.c`
Dual-bus regmap driver for Epson RX-6110 SA that supports only time read/set but performs fairly strict device initialization. Important pieces are the `rx6110_rtc_tm_to_data()` / `rx6110_data_to_rtc_tm()` converters, `rx6110_init()` with a fixed register patch and flag clearing, and the SPI/I2C-specific regmap configurations feeding a shared `rx6110_probe()`. Study notes: the file explicitly constrains years to the current century (`2000..2099`), documents the hardware’s bad leap-year handling for 2100, and uses `ffs()` on the weekday mask without an obvious `-1`, so weekday indexing is worth checking carefully.
