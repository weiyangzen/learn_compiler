# Research: sources/bpf-next/drivers/regulator/tps51632-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps51632-regulator.c`
Purpose: I2C/regmap regulator driver for TPS51632 DVFS buck controller, exposing one linear regulator and programming PWM DVFS/base/max voltage policy. Important pieces are `tps51632_dcdc_set_ramp_delay()`, `tps51632_init_dcdc()`, the `tps51632_regmap_config`, and OF booleans `ti,enable-pwm-dvfs` / `ti,dvfs-step-20mV`; `VMAX` is handled specially because hardware locks it after first write. Dependencies/integration: i2c driver, regmap, regulator core linear helpers, OF/platform data translation via `struct tps51632_regulator_platform_data`. Risks/study notes: voltage limits are validated only when PWM DVFS is enabled; `TPS51632_VOLT_VSEL()` assumes 10 mV steps and fixed min; inaccessible reg ranges are constrained by `is_read_reg()`/`is_write_reg()` rather than generic max-register access alone.
