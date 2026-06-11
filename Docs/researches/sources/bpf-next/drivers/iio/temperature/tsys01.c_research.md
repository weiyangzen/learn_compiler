# Research: sources/bpf-next/drivers/iio/temperature/tsys01.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/temperature/tsys01.c`
- **Purpose:** TSYS01 temperature driver built on shared Measurement-Specialties I2C helper callbacks.
- **Key symbols:** `struct tsys01_dev` stores helper function pointers; `tsys01_read_temperature()` runs conversion and applies the PROM-based polynomial; `tsys01_read_prom()` loads and logs all eight PROM words.
- **Dependencies:** IIO core, mutex, shared `ms_sensors_i2c` helper API from `../common/ms_sensors/`.
- **Integration role:** Probe resets the device, reads PROM calibration, validates it, then exposes one processed temperature channel in milli-Celsius.
- **Risks / study notes:** `tsys01_crc_valid()` visibly sums `n_prom[0]` on every iteration instead of `n_prom[cnt]`; that logic looks suspect and is the first thing to re-check. Temperature conversion is serialized with a mutex because conversion/read is multi-step.
