# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-ltc4306.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-ltc4306.c`
- Purpose: driver for LTC4305/LTC4306 mux/switch chips, including optional GPIO exposure on LTC4306.
- Important symbols: chip descriptors in `chips[]`; register definitions like `LTC_REG_SWITCH`; mux callbacks `ltc4306_select_mux()`/`ltc4306_deselect_mux()`; GPIO chip methods backed by regmap.
- Configuration/data flow: OF or `i2c_device_id` selects chip variant; optional properties enable upstream/downstream accelerators and idle disconnect; optional `enable` GPIO resets/enables the chip.
- Dependencies: regmap over I2C, generic mux core with `I2C_MUX_LOCKED`, optional gpiolib integration, OF/property helpers.
- Integration role: concrete chip driver building child adapters through the generic mux core while also exporting chip GPIOs when supported.
- Risks: probe treats inability to write/read config/switch registers as absence; GPIO direction/config semantics depend on chip bit layout and regmap writes succeeding.
- Study notes: useful example of a mux device that is both an I2C mux and a GPIO provider.
