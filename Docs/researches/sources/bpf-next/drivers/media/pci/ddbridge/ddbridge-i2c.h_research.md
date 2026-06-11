# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-i2c.h

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-i2c.h`
- Purpose: I2C init/release declarations plus a set of small helper wrappers around `i2c_transfer()`.
- Important symbols: `ddb_i2c_init()`, `ddb_i2c_release()`, helpers like `i2c_io()`, `i2c_read_regs16()`, `i2c_write_reg16()`.
- Integration: heavily used by `ddbridge-core.c` for board probing, tuner pinging, sensor reads, EEPROM/serial access, and LED/XO2 programming.
- Risks/study notes: helpers normalize success to `0` and failure to `-1`, which is convenient but loses richer kernel error codes.
