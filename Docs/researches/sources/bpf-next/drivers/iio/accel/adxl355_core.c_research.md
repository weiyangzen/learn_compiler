# Research: sources/bpf-next/drivers/iio/accel/adxl355_core.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl355_core.c`
- Purpose: common IIO core for ADXL355/ADXL359, supporting 20-bit XYZ accel reads, temperature reads, ODR/high-pass-filter configuration, per-axis calibration bias, and triggered-buffer capture via a DRDY-trigger.
- Important symbols/configuration: register access tables; `adxl35x_chip_info[]`; `struct adxl355_data`; `adxl355_setup()`; `adxl355_set_odr()`, `adxl355_set_hpf_3db()`, `adxl355_set_calibbias()`; dynamic `adxl355_hpf_3db_table`; trigger plumbing in `adxl355_probe_trigger()` and `adxl355_trigger_handler()`.
- Dependencies/integration: uses regmap, IIO direct mode plus triggered-buffer APIs, optional named IRQ `"DRDY"`, and a software reset / shadow-register verification sequence during setup. Transport drivers provide only regmap plus chip descriptor.
- Visible behavior/study notes: setup reads ID registers, compares a small shadow-register block across resets, disables DRDY until trigger activation, computes HPF availability based on current ODR, and keeps operation-mode changes serialized under `data->lock`.
- Risks: `adxl355_setup()` warns against `ADXL355_PARTID_VAL` directly instead of `chip_info->part_id`, so ADXL359 will spuriously warn even if supported; the visible code never programs a nonzero initial ODR/HPF explicitly, relying on zero-initialized enums and device reset defaults; trigger support depends on a firmware IRQ named `"DRDY"` and otherwise silently falls back to untriggered direct mode.
