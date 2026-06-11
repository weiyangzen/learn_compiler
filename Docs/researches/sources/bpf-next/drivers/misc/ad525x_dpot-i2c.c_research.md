# Research: sources/bpf-next/drivers/misc/ad525x_dpot-i2c.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/misc/ad525x_dpot-i2c.c`
- Purpose: I2C/SMBus transport shim for the generic Analog Devices digital potentiometer core.
- Important symbols: the `write_*`/`read_*` helpers wrap SMBus byte/byte-data/word-data calls; `bops` packages them into `struct ad_dpot_bus_ops`; `ad_dpot_i2c_probe()` builds `struct ad_dpot_bus_data` and calls `ad_dpot_probe()` with the device ID’s `driver_data` and `name`; `ad_dpot_id[]` enumerates supported I2C parts.
- Dependencies/configuration: depends on the generic core interface in `ad525x_dpot.h`, Linux I2C SMBus helpers, and `CONFIG_AD525X_DPOT_I2C` build wiring from Kconfig/Makefile. Only legacy `i2c_device_id` matching is visible here.
- Integration role: this file contains no device-specific policy; it just adapts bus I/O so the shared core can handle sysfs/user-facing logic for multiple chips.
- Risks: probe requires `I2C_FUNC_SMBUS_WORD_DATA` unconditionally, which may reject adapters even for chips that only need simpler transactions. There is no visible OF/ACPI match table in this transport layer.
- Study notes: `id->driver_data` is the key variant selector passed to the common core. The bus-ops abstraction is the main architectural hook: I2C and SPI drivers differ almost entirely in how they fill `bops`.
