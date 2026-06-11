# Research: sources/bpf-next/drivers/iio/gyro/st_gyro_buffer.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/st_gyro_buffer.c`
Purpose: buffer glue for ST gyroscopes built on the shared ST sensors framework.
Important symbols: `st_gyro_trig_set_state()` forwards DRDY IRQ toggling to `st_sensors_set_dataready_irq()`, and buffer pre/post hooks enable only requested axes while the buffer runs.
Dependencies/integration: entirely dependent on `st_sensors_*` common helpers and used from `st_gyro_core.c`.
Risks/study notes: error handling in `postenable` restores “all axes enabled” rather than previous mask, which is pragmatic but not state-preserving.
