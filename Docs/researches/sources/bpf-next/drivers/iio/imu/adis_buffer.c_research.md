# Research: sources/bpf-next/drivers/iio/imu/adis_buffer.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/adis_buffer.c`
Purpose: common ADIS buffered-capture helper that builds SPI transfer layouts for direct register scans or burst-mode scans. Important symbols are `adis_update_scan_mode()`, `adis_update_scan_mode_burst()`, the `adis->xfer`/`adis->buffer` allocations, and `devm_adis_setup_buffer_and_trigger_with_attrs()`. Integration role: every ADIS-family driver relies on this to materialize scan masks into SPI messages and to connect IIO triggered buffers with optional extra buffer attributes. Risks/study notes: buffer layout depends on `scan_bytes`, `storagebits`, `burst_len`, `burst_max_len`, and `burst_extra_len`; callers that mutate burst format at runtime must keep these fields coherent or reads will desynchronize.
