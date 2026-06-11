# Research: sources/bpf-next/drivers/iio/gyro/st_gyro.h

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/st_gyro.h`
Purpose: small shared header for ST gyroscope family drivers.
Important symbols: canonical device-name strings, buffer helper prototypes, and the `ST_GYRO_TRIGGER_SET_STATE` macro which becomes `NULL` when buffers are disabled.
Integration role: ties transport/core/buffer files together and makes buffer support compile-time optional.
Risks/study notes: device-name strings are central for settings lookup in the core and for OF/SPI/I2C wrapper matching.
