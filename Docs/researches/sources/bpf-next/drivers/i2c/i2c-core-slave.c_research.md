# Research: sources/bpf-next/drivers/i2c/i2c-core-slave.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-core-slave.c`
- Purpose: core support for I2C slave-mode client registration, callback dispatch, and simple firmware-side slave-mode detection.
- Important symbols: `i2c_slave_register()`, `i2c_slave_unregister()`, `i2c_slave_event()`, `i2c_detect_slave_mode()`.
- Configuration/data flow: registration requires adapter algorithm hooks `reg_slave`/`unreg_slave`; 7-bit slave addresses are strictly validated unless ten-bit is used; callbacks are stored in `client->slave_cb`.
- Dependencies: core lock wrappers `i2c_lock_bus()`/`i2c_unlock_bus()`, adapter algo methods, OF/ACPI fwnode inspection, and `trace/events/i2c_slave.h`.
- Integration role: used by slave-mode drivers such as the EEPROM simulator and testunit; also used by SMBus host-notify slave emulation in `i2c-smbus.c`.
- Risks: slave-capable adapters are optional, so callers must handle `-EOPNOTSUPP`; address-collision warnings are advisory if `I2C_CLIENT_SLAVE` flag is absent.
- Study notes: this file is deliberately small; most behavior lives in adapter-specific `reg_slave` implementations and per-client callbacks.
