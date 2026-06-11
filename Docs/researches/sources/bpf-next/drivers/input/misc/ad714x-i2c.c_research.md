# Research: sources/bpf-next/drivers/input/misc/ad714x-i2c.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/ad714x-i2c.c`
I2C bus wrapper for the shared AD714x capacitive-touch core. It implements 16-bit big-endian register reads/writes with `i2c_master_send()`/`i2c_master_recv()`, then delegates all higher-level device logic to `ad714x_probe()` and shared PM (`ad714x_pm`). Integration is through I2C ids for multiple AD714x variants and BUS_I2C tagging; most functional behavior is intentionally outside this file.
