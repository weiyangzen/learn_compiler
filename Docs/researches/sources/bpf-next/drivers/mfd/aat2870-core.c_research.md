# Research: sources/bpf-next/drivers/mfd/aat2870-core.c

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/mfd/aat2870-core.c`
- Purpose: MFD core for the AnalogicTech AAT2870, exposing backlight and four LDO regulators with a small software register cache.
- Important symbols: `aat2870_regs[]` defines register readability/writeability and reset defaults; `aat2870_read()` / `write()` / `update()` wrap raw I2C access under `io_lock`; `aat2870_enable()` / `disable()` drive an optional enable GPIO; `aat2870_devs[]` describes one backlight and four regulator children; suspend/resume fully power-cycle and restore cached writable registers.
- Dependencies: I2C byte transfers, GPIO, `mfd_add_devices()`, platform data for subdevice payloads and optional board init/uninit hooks, debugfs when enabled.
- Integration role: root driver that owns the device-wide cache and shares function pointers with children through `struct aat2870_data`.
- Risks: `aat2870->reg_cache = aat2870_regs` points all instances at one mutable global cache, so multiple devices would share cached values; `aat2870_i2c_probe()` dereferences `pdata` without a null check; `aat2870_reg_write_file()` does not advance past the parsed address before parsing the value, so debugfs writes likely reread the address token.
- Study notes: registers marked unreadable are served entirely from cache; debugfs dumping respects readable vs cached-only semantics.
