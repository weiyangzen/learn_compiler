# Research: sources/bpf-next/drivers/iio/chemical/scd4x.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/scd4x.c`
Standalone I2C IIO driver for Sensirion SCD40/SCD41 sensors, covering measurement reads, temperature/pressure compensation, ASC/FRC calibration, triggered buffer support, and regulator-backed PM. Important symbols are `enum scd4x_cmd`, `scd4x_read()/write()/write_and_fetch()`, `scd4x_wait_meas_poll()`, `scd4x_info`, `scd4x_channels`, and `scd4x_probe()`. Dependencies are CRC8 helpers, I2C, IIO buffer/trigger plumbing, regulators, and OF matches `"sensirion,scd40"`/`"sensirion,scd41"`; unlike SCD30 this file owns both core logic and transport. Risks: many commands stop/start measurement around access, so timing behavior matters; `CMD_GET_AMB_PRESSURE` shares opcode with `CMD_SET_AMB_PRESSURE`; forced calibration has a dedicated write-then-read path that is easy to regress.
