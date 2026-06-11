# Research: sources/bpf-next/drivers/input/touchscreen/rohm_bu21023.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/rohm_bu21023.c`
- Purpose: ROHM BU21023/24 dual-touch resistive controller driver with firmware download, manual calibration, and runtime axis transform controls.
- Key symbols/config: large register map drives initialization; `rohm_ts_manual_calibration()` iteratively tunes calibration registers; `rohm_ts_load_firmware()` loads `bu21023.bin`; sysfs `swap_xy`, `inv_x`, `inv_y` toggle bits in `COMMON_SETUP2`.
- Dependencies/integration: I2C SMBus plus raw transfer, threaded IRQ, firmware loader, MT slot assignment, sysfs attribute groups.
- Risks/study notes: many hard-coded panel/default tuning constants are board-sensitive; calibration/firmware flows have many register writes and retry loops, so hardware errata handling is central; open/close lazily powers the chip, meaning first-use path is important.
