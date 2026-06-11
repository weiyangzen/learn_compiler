# Research: sources/bpf-next/drivers/mfd/cgbc-core.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/cgbc-core.c`
- Purpose: core driver for the Congatec Board Controller, exposing watchdog/GPIO/I2C/hwmon/backlight children through an I/O-port command/session protocol.
- Important symbols: session/command register layout macros, `cgbc_session_request()/release()`, exported `cgbc_command()`, child cell list `cgbc_devs[]`, DMI-based module init.
- Dependencies/config: x86 DMI detection for specific boards, I/O port resources, synchronous polling with `readx_poll_timeout`, mutex serialization, sysfs attribute `cgbc_version`.
- Integration role: module init checks DMI and synthesizes a platform device with fixed I/O resources; probe maps ports, opens a controller session, queries firmware version, then registers MFD children. `cgbc_command()` is the shared transport API for children.
- Risks: platform device is created before driver registration in init and removed separately on exit; command protocol is timing-sensitive and uses ad hoc checksum/mode switching; only DMI-listed boards are supported.
- Study notes: unlike regmap-based MFDs, this core exports a packet protocol function and keeps the session open for the device lifetime.
