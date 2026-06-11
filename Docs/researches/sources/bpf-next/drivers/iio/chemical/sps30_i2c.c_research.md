# Research: sources/bpf-next/drivers/iio/chemical/sps30_i2c.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/sps30_i2c.c`
I2C binding for SPS30, implementing command encoding, per-word CRC8 expansion/stripping, readiness polling, info reads, and ops required by the core. Key symbols are `sps30_i2c_command()`, `sps30_i2c_read_meas()`, `sps30_i2c_show_info()`, and `sps30_i2c_ops`. It depends on `sps30_probe()`, `I2C_FUNC_I2C`, CRC8 table setup, and the sensor’s “no repeated start” behavior. Risks: fixed 1-second sleep before checking measurement readiness trades simplicity for latency; reset recovery intentionally sends a stop command to heal bus glitches.
