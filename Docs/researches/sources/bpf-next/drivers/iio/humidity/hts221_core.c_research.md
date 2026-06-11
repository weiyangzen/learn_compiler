# Research: sources/bpf-next/drivers/iio/humidity/hts221_core.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/hts221_core.c`
Purpose: main HTS221 logic: identification, calibration parsing, scale/offset math, ODR/oversampling control, one-shot reads, and shared PM behavior. Important symbols: ODR/AVG tables, calibration parsers `hts221_parse_temp_caldata()` / `hts221_parse_rh_caldata()`, scale/offset helpers, `hts221_read_oneshot()`, and exported `hts221_probe()`. Dependencies: regmap, regulator `"vdd"`, IIO direct-mode claims, sysfs availability attributes, and optional trigger support from `hts221_buffer.c`. Integration role: transport frontends call `hts221_probe()` with a regmap; the core validates WHOAMI, enables BDU, initializes ODR and oversampling, computes linear conversion parameters from OTP calibration, and registers the IIO device. Risks/study notes: one-shot reads power the sensor on for `msleep(50)` every time rather than polling status; calibration-derived `slope`/`b_gen` are central to processed values and worth tracing carefully; PM resume only reenables the device if `hw->enabled` was set before suspend.
