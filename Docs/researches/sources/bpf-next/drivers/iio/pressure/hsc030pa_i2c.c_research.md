# Research: sources/bpf-next/drivers/iio/pressure/hsc030pa_i2c.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/hsc030pa_i2c.c`
- Purpose: I2C transport shim for Honeywell HSC/SSC pressure sensors; delegates all sensor logic to shared `hsc_common_probe()`.
- Key symbols: `hsc_i2c_recv()` sleeps `HSC_RESP_TIME_MS`, performs a single `i2c_transfer()` read of `HSC_REG_MEASUREMENT_RD_SIZE` into `data->buffer`; `hsc_i2c_probe()` gates on `I2C_FUNC_I2C`.
- Dependencies/integration: depends on `hsc030pa.h` for `struct hsc_data`, constants, and shared probe; binds via OF `"honeywell,hsc030pa"` and I2C ID `"hsc030pa"`.
- Risks/study notes: transport layer is intentionally thin; timing and parsing risks live in the unseen common core. Partial-transfer handling is correct (`ret != 1` -> `-EIO`).
