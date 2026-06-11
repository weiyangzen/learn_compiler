# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-i2c.c

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-i2c.c`
- Purpose: I2C transport layer for `em28xx`, covering three hardware algorithms: normal `em28xx`, legacy `em2800`, and `em25xx` bus B.
- Important symbols: timeout logic in `em28xx_i2c_timeout()`; backend send/recv helpers (`em28xx_i2c_*`, `em2800_i2c_*`, `em25xx_bus_B_*`); adapter entrypoint `em28xx_i2c_xfer()`; EEPROM/hash helpers `em28xx_i2c_eeprom()` and `em28xx_hash_mem()`; adapter registration in `em28xx_i2c_register()`.
- Dependencies/integration: uses low-level USB register access callbacks from `struct em28xx`; exposes a normal kernel `i2c_algorithm`; bus switching is done by toggling `EM2874_I2C_SECONDARY_BUS_SELECT` in `EM28XX_R06_I2C_CLK`; EEPROM parsing feeds `dev->hash`, `dev->eedata`, `dev->analog_xfer_mode`, and board detection inputs.
- Risks/study notes: there are hard payload limits (4 bytes on `em2800`, 64 elsewhere) and several backend-specific quirks; comments explicitly note false positives on bus B probing and zero-length/no-device oddities on secondary buses. The visible protocol is 7-bit I2C at the API boundary but helpers shift to 8-bit addresses internally, so address handling is worth tracing carefully.
