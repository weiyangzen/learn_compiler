# Research: sources/bpf-next/drivers/thermal/tegra/tegra30-tsensor.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/tegra/tegra30-tsensor.c`
- Purpose: full Tegra30 thermal sensor driver handling MMIO registers, fuse-based calibration, DT thermal-zone registration, interrupts, and suspend/resume.
- Important symbols: `tegra_tsensor`, `tegra_tsensor_channel`, `tegra_tsensor_hw_enable()/disable()`, `tegra_tsensor_get_temp()`, `tegra_tsensor_temp_to_counter()`, `tegra_tsensor_set_trips()`, ISR helpers, `tegra_tsensor_nvmem_setup()`, probe/PM ops.
- Dependencies: clocks, reset controller, Tegra fuse API, thermal core, hwmon bridge, IRQs, device tree. Hardware calibration uses fuse registers like `TEGRA30_FUSE_TSENSOR_CALIB` and spare bits.
- Integration role: registers up to two DT-backed thermal zones, translates between raw counters and milli-Celsius via calibrated quadratic formulas, programs HW thresholds for hot/critical handling, and emits `thermal_zone_device_update()` on interrupts.
- Risks: calibration path is brittle and fuse-version dependent; counter-to-temp math mixes integer rounding and a square root, so invalid or marginal calibration data can break both readings and trip programming; there is explicit race avoidance around `set_trips()` and IRQ enable, indicating sensitive register sharing.
- Study notes: this file is the richest example of a “native hardware” thermal driver in the subset, contrasting with BPMP/MMIO/IIO wrappers. The channel swap for older ATE versions is especially notable hardware bring-up knowledge encoded in software.
