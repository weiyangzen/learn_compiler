# Research: sources/bpf-next/drivers/input/misc/adxl34x-i2c.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/adxl34x-i2c.c`
- Purpose: I2C transport wrapper for the ADXL345/346 core.
- Important symbols: SMBus byte/block helpers, raw-I2C fallback `adxl34x_i2c_read_block()`, `adxl34x_smbus_bops` and `adxl34x_i2c_bops`.
- Dependencies: I2C core, OF match table, shared core in `adxl34x.c`.
- Integration role: checks adapter capabilities, chooses block-read method, calls `adxl34x_probe()`, and wires PM/sysfs groups through the `i2c_driver`.
- Risks: raw fallback uses separate `i2c_master_send()` and `i2c_master_recv()` calls rather than a combined transaction.
- Study notes: runtime device-model differences are delegated to the common core; this file is almost entirely transport glue.
