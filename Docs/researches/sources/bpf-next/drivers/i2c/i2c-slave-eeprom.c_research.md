# Research: sources/bpf-next/drivers/i2c/i2c-slave-eeprom.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-slave-eeprom.c`
- Purpose: slave-mode EEPROM simulator exposing backing storage through sysfs and serving bytes over I2C slave callbacks.
- Important symbols: `struct eeprom_data`, `i2c_slave_eeprom_slave_cb()`, binary sysfs attribute `slave-eeprom`, `I2C_SLAVE_DEVICE_MAGIC()`-encoded device IDs.
- Configuration/data flow: ID `driver_data` encodes capacity, 8-bit vs 16-bit address mode, and read-only flag; initial contents come from optional `firmware-name`, otherwise buffer is filled with `0xff`.
- Dependencies: slave-core registration, sysfs bin attributes, firmware loading, and spinlocks for concurrent sysfs/I2C access.
- Integration role: a test/simulation client driver exercising slave-mode infrastructure and providing a controllable EEPROM-like endpoint.
- Risks: callback behavior around partial address writes is explicitly called out as a FIXME; read-only is enforced only on slave write path, not sysfs writes.
- Study notes: the event callback is the whole device model; track `idx_write_cnt`, `buffer_idx`, and `address_mask` to see how sequential EEPROM semantics are approximated.
