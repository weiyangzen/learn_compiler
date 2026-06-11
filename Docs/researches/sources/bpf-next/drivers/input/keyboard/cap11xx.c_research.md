# Research: sources/bpf-next/drivers/input/keyboard/cap11xx.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/cap11xx.c`
- Purpose: I2C/regmap driver for Microchip CAP11xx capacitive touch sensors, exposing touch channels as keys and optionally exposing device LEDs.
- Important symbols/config: `struct cap11xx_priv`, per-model capability table `struct cap11xx_hw_model`, regmap defaults/volatile policy, DT properties for gain, IRQ polarity, delta sensitivity, thresholds, calibration sensitivity, signal guard, and `linux,keycodes`.
- Dependencies/integration: uses I2C, regmap, input core, OF parsing, optional LED class registration, and threaded IRQ handling; model selection comes from OF/I2C match data.
- Risks: behavior varies materially by model flags (`has_gain`, `has_signal_guard`, etc.); deep sleep is intentionally skipped when LEDs are present; there is a visibly broken unused macro `CAP11XX_REG_SENSOR_CALIB` referencing undefined `X`; probe logs the model twice.
- Study notes: interrupt handling must first clear/deassert the main-control interrupt bit before reading status; per-channel calibration sensitivities are packed 2 bits each into two registers; default keycodes are sequential `KEY_A + i`.
