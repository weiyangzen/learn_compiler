# Research: sources/bpf-next/drivers/hwmon/da9055-hwmon.c

Source group: `group-001882-1c55d8243499`
Grouped report: `Docs/researches/groups/group-001882-1c55d8243499_research.md`

## `sources/bpf-next/drivers/hwmon/da9055-hwmon.c`
- Purpose: hwmon platform driver for the Dialog DA9055 PMIC, exposing `VSYS`, `ADC IN1..3`, and junction temperature via sysfs.
- Important symbols: `struct da9055_hwmon` holds the parent `struct da9055`, `hwmon_lock`, `irq_lock`, and a `completion`; `da9055_adc_manual_read()` drives one-shot ADC conversions; `da9055_auto_ch_show()` uses auto mode for voltage channels; `da9055_tjunc_show()` converts raw ADC plus `DA9055_REG_T_OFFSET` into Celsius.
- Dependencies: DA9055 MFD register helpers (`da9055_reg_read/write/update`), platform IRQ `"HWMON"`, hwmon sysfs helpers (`SENSOR_DEVICE_ATTR_RO`, `ATTRIBUTE_GROUPS`).
- Integration role: child driver under the DA9055 MFD parent; probe requests the ADC IRQ and registers a hwmon device with attribute groups.
- Risks: `da9055_adc_manual_read()` waits on `done` but never reinitializes the completion before a new conversion, so a prior IRQ completion could let later reads return stale results; manual temperature reads serialize on `irq_lock` only, while auto-mode voltage reads use a separate `hwmon_lock`, so mixed access relies on hardware tolerating that split.
- Study notes: voltage conversion differs for `VSYS` vs `ADCINx`; temperature uses a fixed linear formula from the chip comment and trim register, not a generic hwmon helper.
