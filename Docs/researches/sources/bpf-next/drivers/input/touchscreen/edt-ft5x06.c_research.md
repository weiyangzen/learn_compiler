# Research: sources/bpf-next/drivers/input/touchscreen/edt-ft5x06.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/edt-ft5x06.c`
- Purpose: feature-rich I2C driver for EDT/FocalTech FT5x06-family controllers, including several firmware generations, sysfs tuning, optional factory/debugfs mode, suspend power control, and multitouch reporting.
- Important symbols: `struct edt_ft5x06_ts_data` stores firmware flavor, register map, cached tunables, and data format details; `edt_ft5x06_ts_identify()` distinguishes M06/M09/M12/EV_FT/GENERIC_FT and may replace regmap with custom M06 CRC-framed accessors; ISR `edt_ft5x06_ts_isr()` decodes point records with per-version layout differences.
- Configuration/dependencies: uses regulators `vcc`/`iovcc`, optional `reset`/`wake` GPIOs, OF/device properties for `threshold`, `gain`, `offset`, `offset-x`, `offset-y`, `report-rate-hz`, and debugfs when enabled; matched chip data sets `max_support_points`.
- Integration role: probe powers the chip with strict delays, identifies firmware family, selects register addresses/data packet format, programs defaults, registers an MT device, exposes sysfs attributes, and optionally debugfs raw/factory access.
- Risks/study notes: support matrix is heavily heuristic for “generic” firmwares; M06 factory/work-mode switching disables IRQs and allocates large raw buffers lazily; many regmap writes in restore/default paths ignore return codes, so partial reconfiguration is possible.
