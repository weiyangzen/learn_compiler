# Research: sources/bpf-next/drivers/leds/leds-pca995x.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-pca995x.c`
- Purpose: regmap-based driver for NXP PCA9952/PCA9955B/PCA9956B LED drivers.
- Important symbols/config: `pca995x_chipdef` (`num_leds`, `pwm_base`, `irefall`), `PCA995X_LEDOUT0`, `PCA995X_IREFALL_HALF_CFG`.
- Core behavior: brightness `FULL` selects direct-on mode, `OFF` selects off mode, intermediate values write a per-channel PWM register and switch that channel to PWM mode.
- Integration role: I2C driver expecting firmware child nodes with `reg`; probe registers LEDs, sets MODE1 normal mode, and programs global output current via `IREFALL`.
- Dependencies: regmap, fwnode child walking, LED class.
- Risks/study notes: `chipdef->num_leds` is not used to bound child `reg` against the device-specific output count; probe iterates `PCA995X_MAX_OUTPUTS` slots, so invalid child definitions can target unused channels unless caught externally.
