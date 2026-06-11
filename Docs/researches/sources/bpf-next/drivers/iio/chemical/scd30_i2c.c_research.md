# Research: sources/bpf-next/drivers/iio/chemical/scd30_i2c.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/scd30_i2c.c`
I2C transport binding for SCD30, mapping generic core commands to 16-bit wire commands and handling Sensirion CRC8-framed payloads. Important pieces are `scd30_i2c_cmd_lookup_tbl`, `scd30_i2c_command()`, `scd30_i2c_xfer()`, and `scd30_i2c_probe()`; `CMD_STOP_MEAS` and `CMD_RESET` suppress argument bytes. It depends on the core namespace export `scd30_probe`, Linux CRC8 helpers, and `I2C_FUNC_I2C`; integration is a thin adapter with DT match `"sensirion,scd30"`. Risk points are fixed buffer sizing, strict full-length send/recv checks, and the “no repeated start” assumption, which is device-specific and central to correctness.
