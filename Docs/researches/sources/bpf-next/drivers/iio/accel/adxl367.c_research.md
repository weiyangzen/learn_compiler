# Research: sources/bpf-next/drivers/iio/accel/adxl367.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl367.c`
- Core IIO driver for the ADXL367 accelerometer family subset shown here: owns register map definitions, device state (`struct adxl367_state`), channel/event/FIFO descriptions, IRQ handling, and the exported `adxl367_probe()` setup path.
- Key mechanics: most reconfiguration paths force standby via `adxl367_set_measure_en(false)` before touching range/ODR/activity/FIFO registers, then re-enable measurement; scan-mask to FIFO-format mapping is encoded by `adxl367_fifo_formats[]` plus `adxl367_channel_masks[]`; transport-specific FIFO reads are delegated through `struct adxl367_ops->read_fifo`.
- IIO integration is full-featured: direct reads (`read_raw`), writable ODR/range, threshold events, hwfifo watermark sysfs, buffered capture via `devm_iio_kfifo_buffer_setup_ext()`, and threaded IRQ delivery through `adxl367_irq_handler()`.
- Risks/study notes: `adxl367_events[]` advertises `IIO_EV_TYPE_MAG_REFERENCED` while pushed events use `IIO_EV_TYPE_THRESH`, so event metadata vs runtime event code is visibly inconsistent; FIFO interrupt handling keys off `ADXL367_STATUS_FIFO_FULL_MASK` even though the enabled interrupt bit is named watermark; several setters leave the device in standby if a later write fails because there is no unwind path.
