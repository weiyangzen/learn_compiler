# Research: sources/bpf-next/drivers/iio/imu/smi330/smi330_i2c.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/smi330/smi330_i2c.c`
Purpose: I2C transport adapter for SMI330 using a custom regmap bus because reads include two dummy bytes. Key symbols are `SMI330_NUM_DUMMY_BYTES`, `smi330_regmap_i2c_read()`, and `smi330_i2c_probe()`. Dependencies are raw `i2c_transfer`, SMBus block writes, shared `smi330_regmap_config`, and `smi330_core_probe()`. Risk/study note: the receive buffer size is tied to `SMI330_SCAN_LEN`, so any scan-layout expansion would need transport-side buffer auditing too.
