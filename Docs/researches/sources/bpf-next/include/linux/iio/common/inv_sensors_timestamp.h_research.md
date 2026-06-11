# Research: sources/bpf-next/include/linux/iio/common/inv_sensors_timestamp.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/common/inv_sensors_timestamp.h`
- Purpose: timestamp estimation and reconstruction helpers for InvenSense sensors, especially FIFO/interrupt-driven sampling.
- Important symbols: `struct inv_sensors_timestamp_chip`, `inv_sensors_timestamp_interval`, `inv_sensors_timestamp_acc`, `inv_sensors_timestamp`, and APIs for init, ODR updates, interrupt handling, FIFO application, reset, and `inv_sensors_timestamp_pop()`.
- Dependencies/integration: standalone logic header for drivers that need to derive per-sample timestamps from chip clock characteristics and interrupt cadence.
- Risks: correctness depends on configured `clock_period`, jitter, and multiplier updates. FIFO and non-FIFO paths may differ via `inv_sensors_timestamp_update_odr()`.
- Study notes: the key model is “interrupt gives an anchor, library interpolates sample timestamps.”
