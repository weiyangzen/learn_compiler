# Research: sources/bpf-next/drivers/macintosh/ams/ams-i2c.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/ams/ams-i2c.c`
- Purpose: I2C backend for Apple Motion Sensor hardware.
- Important symbols/config: AMS register map and commands, `ams_i2c_cmd()`, `ams_i2c_probe()/remove()`, backend callbacks `ams_i2c_get_xyz()`, `ams_i2c_clear_irq()`, `ams_i2c_get_vendor()`.
- Dependencies/integration: installs an `i2c_driver`, fills `ams_info` callback slots, then calls `ams_sensor_attach()` to expose sysfs/input behavior.
- Risks/study notes: several low-level helpers ignore or collapse SMBus errors into generic failure; version checks are hard-coded and can reject unexpected-but-compatible firmware.
