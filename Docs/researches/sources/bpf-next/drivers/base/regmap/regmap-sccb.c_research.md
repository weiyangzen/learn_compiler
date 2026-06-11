# Research: sources/bpf-next/drivers/base/regmap/regmap-sccb.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-sccb.c`
- Purpose/integration: implements SCCB-over-I2C for 8-bit register / 8-bit value devices, using a two-phase read (`__i2c_smbus_xfer()` write-byte then read-byte under `i2c_lock_bus`) and standard SMBus byte-data writes. `regmap_get_sccb_bus()` gates support on adapter functionality, and init wrappers forward the chosen bus to core regmap.
- Risks/study notes: SCCB availability is stricter than plain I2C because the code assumes specific SMBus helpers and serialized segment locking. Only the exact 8/8 reg/value layout is accepted; anything else returns `-ENOTSUPP`.
