# Research: sources/bpf-next/drivers/iio/gyro/ssp_gyro_sensor.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/ssp_gyro_sensor.c`
Purpose: Samsung SSP sensorhub gyroscope consumer exposing 3-axis angular velocity through the generic SSP/IIO framework.
Important symbols: raw IIO ops translate sampling frequency to/from SSP delay units; channel macros come from shared SSP headers; `ssp_process_gyro_data()` delegates frame parsing to `ssp_common_process_data()`.
Dependencies/integration: platform driver layered on Samsung SSP common sensor infrastructure, kfifo buffer setup, and namespace import `IIO_SSP_SENSORS`.
Risks/study notes: direct raw axis reads are not implemented, only sample frequency control; most semantics are inherited from opaque SSP helpers outside this subset.
