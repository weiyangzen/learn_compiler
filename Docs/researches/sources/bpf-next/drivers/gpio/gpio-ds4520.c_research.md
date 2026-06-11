# Research: sources/bpf-next/drivers/gpio/gpio-ds4520.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ds4520.c`
Very small I2C/regmap-backed GPIO driver for the Analog Devices DS4520 I/O expander using the generic `gpio-regmap` layer. Probe reads a `reg` property as a per-instance register-page base, creates an 8-bit regmap, and points `gpio_regmap_config` at status, pullup, and control registers. Study note: all semantics are delegated to `gpio-regmap`, so the interesting ABI is the chosen register mapping; if the `reg` property is wrong, the driver will target the wrong page with no extra validation.
