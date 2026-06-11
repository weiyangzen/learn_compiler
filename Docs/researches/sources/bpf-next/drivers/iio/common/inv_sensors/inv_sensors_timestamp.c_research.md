# Research: sources/bpf-next/drivers/iio/common/inv_sensors/inv_sensors_timestamp.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/inv_sensors/inv_sensors_timestamp.c`
Timestamp reconstruction/filtering helper for InvenSense sensors, tracking chip-period estimates, ODR changes, FIFO timing, interrupt intervals, and jitter bounds. Important symbols are `inv_sensors_timestamp_init()`, `inv_sensors_timestamp_update_odr()`, `inv_sensors_timestamp_interrupt()`, `inv_sensors_timestamp_apply_odr()`, and the accumulator helper `inv_update_acc()`. Dependencies are its public header/types, math64 helpers, and consumers that provide chip timing characteristics plus FIFO metadata. Study notes: the algorithm smooths chip clock estimates using a ring buffer and reanchors timestamps when ODR changes; correctness depends on sane jitter bounds and sample counts from the consumer driver.
