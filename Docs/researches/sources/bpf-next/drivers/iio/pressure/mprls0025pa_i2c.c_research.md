# Research: sources/bpf-next/drivers/iio/pressure/mprls0025pa_i2c.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa_i2c.c`
- Purpose: I2C transport frontend for Honeywell MPR sensors.
- Key symbols: `mpr_i2c_read()` via `i2c_master_recv()`, `mpr_i2c_write()` via `i2c_master_send()` of `MPR_PKT_SYNC_LEN`, and probe-time `I2C_FUNC_SMBUS_READ_BYTE` capability check.
- Dependencies/integration: delegates to `mpr_common_probe()` with `client->irq`; OF compatible is `"honeywell,mprls0025pa"`.
- Risks/study notes: write path ignores its `cnt` argument and always sends a 3-byte sync packet, matching current core usage but making the ops contract narrower than its signature suggests.
