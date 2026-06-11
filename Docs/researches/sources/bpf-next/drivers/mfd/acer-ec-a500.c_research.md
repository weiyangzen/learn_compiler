# Research: sources/bpf-next/drivers/mfd/acer-ec-a500.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/acer-ec-a500.c`
- Purpose: I2C MFD core for the Acer Iconia A500 embedded controller; exposes battery and LED child devices and optionally acts as system power controller.
- Important symbols: custom `regmap_bus` using `a500_ec_read()`/`a500_ec_write()`, register IDs like `REG_SHUTDOWN`/`REG_*_REBOOT`, global `a500_ec_client_pm_off`, restart notifier `a500_ec_restart_handler`.
- Dependencies/config: I2C SMBus word transfers, `regmap`, `mfd`, DT match `acer,a500-iconia-ec`, and `of_device_is_system_power_controller()` to opt into poweroff/restart hooks.
- Integration role: probe initializes regmap, adds `acer-a500-iconia-battery` and `acer-a500-iconia-leds`, then wires `pm_power_off` and restart handler if the DT node is marked as system power controller.
- Risks: poweroff/reboot paths ignore SMBus return values; global `a500_ec_client_pm_off` assumes a single active power-controller instance; `a500_ec_read()` sleeps after `REG_CURRENT_NOW`, which is device-specific timing hidden inside the transport layer.
- Study notes: firmware expects command opcode/register pairings, so the regmap abstraction is not generic register I/O; remove path carefully unregisters only if it owns `pm_power_off`.
