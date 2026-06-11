# Research: sources/bpf-next/drivers/iio/adc/ina2xx-adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/ina2xx-adc.c`
- Purpose: IIO driver for TI INA219/220/226/230/231/236 current/power monitors, exposing raw/scale/int-time/oversampling/hardware-gain controls plus buffered polling.
- Key symbols/config: `ina2xx_config[]` captures per-chip LSBs and calibration constants; config setters translate user values to register bitfields; buffered mode is implemented by a kernel thread that polls at `SAMPLING_PERIOD()` and optionally resynchronizes using conversion-ready flags.
- Integration/deps: uses regmap over I2C, OF/I2C matching, optional DT `shunt-resistor`, sysfs attrs for integration-time availability, `in_shunt_resistor`, and `in_allow_async_readout`, plus kfifo buffer support.
- Risks/study notes: buffer thread timing is heuristic and can intentionally drop samples if it falls behind; `allow_async_readout` bypasses conversion-ready checks and may duplicate/skip conversions; direct configuration writes are blocked while buffers are enabled; chip behavior is split between INA219-specific gain/range handling and INA226/236 averaging semantics.
