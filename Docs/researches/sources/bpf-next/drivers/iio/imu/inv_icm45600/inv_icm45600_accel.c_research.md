# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_accel.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_accel.c`
Accelerometer IIO frontend for ICM-456xx: channel definitions, scan masks, direct reads, scale/ODR/bias handling, watermark ops, FIFO parsing, and registration. Key symbols are the scale tables, `inv_icm45600_accel_update_scan_mode()`, `_inv_icm45600_accel_{read_sensor,write_odr}()`, offset conversion helpers, and `inv_icm45600_accel_parse_fifo()`; it depends on core config setters, the shared buffer layer, runtime PM, and timestamp helpers, and visible risks are brittle pointer-equality checks to distinguish scale-table variants plus the need to verify the signed/micro-unit bias math against hardware docs.
