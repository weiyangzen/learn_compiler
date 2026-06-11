# Research: sources/bpf-next/drivers/iio/gyro/itg3200_buffer.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/itg3200_buffer.c`
Purpose: buffer/trigger support layer for the ITG3200 I2C gyroscope.
Important symbols: `itg3200_read_all_channels()` issues a two-message burst read starting at `TEMP_OUT_H`; `itg3200_trigger_handler()` pushes temp+XYZ with timestamp; trigger ops toggle data-ready IRQ enable in `IRQ_CONFIG`.
Dependencies/integration: paired with `itg3200_core.c`, using standard IIO triggered-buffer APIs and manual trigger allocation/requested IRQ.
Risks/study notes: `i2c_transfer()` return value is forwarded directly by `itg3200_read_all_channels()`, so callers treat only negative values as failures and implicitly accept short successful transfers only if transfer count equals 2.
