# Research: sources/bpf-next/drivers/iio/temperature/tsys02d.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/temperature/tsys02d.c`
- **Purpose:** TSYS02D driver using the same Measurement-Specialties helper library, exposing processed temperature and configurable sampling/resolution.
- **Key symbols:** `tsys02d_samp_freq[]` maps `res_index` to advertised sample frequencies; `tsys02d_read_raw()/write_raw()` forward temperature reads and resolution writes to helper functions; `battery_low` is exposed as a custom IIO device attribute.
- **Dependencies:** IIO, shared `ms_sensors_i2c` helper routines, SMBus block/write-byte support.
- **Integration role:** Probe allocates generic `ms_ht_dev`, resets the chip, reads/logs the serial number, and registers a single temp channel plus sampling-frequency sysfs support.
- **Risks / study notes:** “Sampling frequency” here is really a proxy for sensor resolution/latency selection. No OF match table is visible in this file, so binding appears I2C-ID based only in this subset.
