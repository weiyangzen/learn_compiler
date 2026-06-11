# Research: sources/bpf-next/drivers/iio/pressure/bmp280-core.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/bmp280-core.c`
Purpose: monolithic shared core for Bosch BMP085/BMP180/BMP280/BME280/BMP380/BMP580 families, covering calibration parsing, compensation formulas, sampling/oversampling/filter configuration, triggered buffers, optional interrupt-trigger plumbing, BMP580 NVMEM access, and runtime PM. Important symbols/config: `struct bmp280_chip_info` is the central vtable; `bmp280_common_probe()` applies chip defaults and regulators/reset/PM; per-generation helpers like `bmp280_read_calib()`, `bmp380_chip_config()`, `bmp580_nvm_operation()`, and trigger handlers implement family-specific logic. Integration role: bus wrappers supply `regmap` plus match-selected `chip_info`, while this core exports multiple namespaced chip descriptors and PM ops. Risks/study notes: this file mixes six silicon generations with overlapping chip IDs and different raw-data/compensation rules, so the fastest way to study it is `bmp280_common_probe()` first, then the selected `bmp*_chip_info`, then that chip’s `read_*`, `chip_config`, and trigger path.
