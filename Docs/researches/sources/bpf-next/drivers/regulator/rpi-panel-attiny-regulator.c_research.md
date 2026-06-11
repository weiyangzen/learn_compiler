# Research: sources/bpf-next/drivers/regulator/rpi-panel-attiny-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rpi-panel-attiny-regulator.c`
- Purpose: composite I2C driver for the Raspberry Pi 7-inch touchscreen controller MCU, exposing panel power as a regulator, backlight as a backlight device, and reset lines as GPIOs.
- Important symbols/configuration: `struct attiny_lcd` centralizes mutex, cached port state, regmap, and gpiochip; regulator callbacks are `attiny_lcd_power_enable/disable/is_enabled`; backlight writes `REG_PWM`; GPIO operations map logical reset lines through `mappings[]` onto MCU port bits.
- Dependencies/integration: uses regmap over I2C, Linux backlight, gpiochip, and regulator frameworks together. `probe()` validates firmware revision through `REG_ID`, initializes the MCU, registers the regulator `tc358762-power`, the backlight, and a 2-line GPIO chip.
- Risks: a lot of device state is cached in `port_states[]` rather than read back, so out-of-band hardware changes would desynchronize software state. `attiny_i2c_read()` performs separate write and read transfers with fixed delays rather than using repeated-start semantics.
- Study notes: `attiny_gpio_set()` contains a special bridge-reset programming sequence using `REG_ADDR_{H,L}` and `REG_WRITE_DATA_{H,L}`; that path is likely critical to panel bring-up.
