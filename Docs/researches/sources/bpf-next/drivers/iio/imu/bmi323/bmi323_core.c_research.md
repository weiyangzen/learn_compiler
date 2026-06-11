# Research: sources/bpf-next/drivers/iio/imu/bmi323/bmi323_core.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi323/bmi323_core.c`
- Purpose: main IIO core for Bosch BMI323 IMU, covering accel/gyro/temp/step channels, gesture and motion events, triggered buffering, FIFO mode, interrupt handling, probe/init, and runtime PM.
- Important symbols: `struct bmi323_data` is the central state; `bmi323_hw[]` binds per-sensor data/config registers and scale tables; `bmi323_channels[]`, `bmi323_info`, `bmi323_buffer_ops`, and `bmi323_trigger_ops` define the IIO ABI. Extended-register access is serialized through `bmi323_{read,write,update}_ext_reg()` because the datasheet forbids other bus traffic mid-transaction.
- Dependencies/integration: relies heavily on `regmap`, IIO core/buffer/event/trigger APIs, regulators, fwnode IRQ lookup, and register/bitfield definitions from `bmi323.h`. Bus drivers only provide regmap and call `bmi323_core_probe()`, while PM users consume exported `bmi323_core_pm_ops`.
- Risks/study notes: there are many mode interactions to reason about: FIFO requires equal accel/gyro ODRs, tap/step features require accel ODR >= 200 Hz, and runtime PM saves/restores both normal and extended registers. Timestamping is approximate in FIFO mode (`old_fifo_tstamp` to `fifo_tstamp` interpolation), and several paths convert hardware units manually, so unit/range validation is a likely review focus.
