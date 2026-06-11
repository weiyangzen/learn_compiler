# Research: sources/bpf-next/drivers/iio/common/ms_sensors/ms_sensors_i2c.h

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/ms_sensors/ms_sensors_i2c.h`
Public header for the Measurement Specialties helper library. It defines lightweight device structs (`ms_ht_dev`, `ms_tp_hw_data`, `ms_tp_dev`), the PROM word count constant, and function prototypes for all shared helpers. Integration role is to normalize consumer driver state layouts around the common conversion code. Study note: struct fields are minimal and intentionally leave sensor-specific policy to callers.
