# Research: sources/bpf-next/drivers/iio/gyro/fxas21002c_core.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/fxas21002c_core.c`
Purpose: regmap-field-based core for NXP FXAS21002C with runtime PM, configurable ODR/LPF/HPF/range, regulators, optional data-ready trigger, and buffered capture.
Important symbols: `fxas21002c_reg_fields[]` decomposes register bits into `regmap_field` objects; helper converters map between encoded values and human-visible ODR/filter/range settings; `fxas21002c_write()` temporarily moves the chip to READY before field writes; trigger path timestamps in hard IRQ and performs nested poll in threaded IRQ.
Dependencies/integration: requires transport regmap, regulators `vdd`/`vddio`, IIO trigger/buffer, runtime and system PM, exported namespace `IIO_FXAS21002C`.
Risks/study notes: `F_THS` is mapped onto `FXAS21002C_REG_RT_SRC` rather than `RT_THS`, which looks suspicious from the visible map; trigger probe logs “using INT2” unconditionally after the INT1 check, so the message path is misleading.
