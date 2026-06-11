# Research: sources/bpf-next/drivers/iio/accel/Makefile

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/Makefile`
- Purpose: build wiring for accelerometer drivers.
- Important symbols/configuration: maps each Kconfig symbol to built objects; reusable cores are explicit (`adxl313_core.o`, `adxl345_core.o`, `adxl355_core.o`, `bma220_core.o`, `bma400_core.o`, etc.) with transport objects built separately.
- Dependencies/integration: mirrors the Kconfig split between hidden core symbols and visible transport symbols; composite objects exist for `st_accel` via `st_accel-y` plus optional `st_accel_buffer.o`.
- Risks/study notes: name consistency between Kconfig and Makefile is critical. This file makes the modular architecture visible: most Analog Devices parts have one core plus I2C/SPI wrappers.
