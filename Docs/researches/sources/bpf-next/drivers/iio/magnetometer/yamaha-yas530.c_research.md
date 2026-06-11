# Research: sources/bpf-next/drivers/iio/magnetometer/yamaha-yas530.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/yamaha-yas530.c`
- Purpose/integration: large multi-variant I2C IIO driver for Yamaha YAS53x magnetometers (`yas530`, `yas532`, `yas533`, `yas537`), with per-chip calibration extraction, compensation formulas, triggered buffering, optional reset GPIO, regulators, and runtime PM.
- Key symbols/config: `yas5xx_chip_info_tbl[]` is the main polymorphic table, selecting chip ID, scaling, temperature reference, calibration readers, measurement functions, offset calibration, and power-on flow. `yas530_get_calibration_data()`, `yas532_get_calibration_data()`, and `yas537_get_calibration_data()` unpack dense OTP bitfields into `yas5xx_calibration`; `yas530_get_measure()` and `yas537_get_measure()` convert raw sensor-specific formats into temperature and XYZ outputs.
- Risks/study notes: this is calibration-heavy code with many undocumented vendor formulas, so the main risk is subtle arithmetic/bitfield mistakes rather than bus plumbing. Runtime PM read paths use `pm_runtime_get_sync()`/`put_autosuspend()` without explicit negative-return handling before measurement. For study, start with the chip-info table, then the calibration extraction functions, then the measurement/linearization pipeline.
