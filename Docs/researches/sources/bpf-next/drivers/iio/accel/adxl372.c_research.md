# Research: sources/bpf-next/drivers/iio/accel/adxl372.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl372.c`
- Core IIO driver for ADXL371/ADXL372: register definitions, chip-variant tables, channel/event definitions, FIFO/trigger support, interrupt handling, and exported `adxl372_probe()`.
- Key structures/config: `struct adxl372_chip_info` distinguishes 371 vs 372 timings and FIFO support; `struct adxl372_state` caches ODR/bandwidth/FIFO/event state; event programming uses per-axis threshold registers and common activity/inactivity timers; buffered mode uses triggered buffers, optional IIO triggers, and `regmap_noinc_read()` from `ADXL372_FIFO_DATA`.
- Integration role: `adxl372_setup()` initializes thresholds, looped activity mode, max ODR/bandwidth, and measurement mode; `adxl372_buffer_setup()` conditionally exposes FIFO and triggers only on FIFO-capable parts; `adxl371_chip_info` disables FIFO because of the noted silicon erratum.
- Risks/study notes: `adxl372_get_status()` masks `status2` with `0x0F`, but the ACT/INACT bits are defined as bits 5 and 4, so `adxl372_push_event()` appears unable to observe them; `write_raw()` changes hardware without `iio_device_claim_direct()`, unlike some sibling drivers; several sysfs helpers use `sprintf()` rather than `sysfs_emit()`.
