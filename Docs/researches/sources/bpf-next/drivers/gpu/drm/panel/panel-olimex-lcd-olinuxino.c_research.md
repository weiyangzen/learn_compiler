# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-olimex-lcd-olinuxino.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-olimex-lcd-olinuxino.c`
- Purpose: Generic DRM panel wrapper for Olimex LCD-OLinuXino displays whose timing/metadata are stored in an onboard EEPROM read over I2C.
- Important symbols/config: `lcd_olinuxino_eeprom` is a packed 256-byte layout with magic, revision, panel info, up to four embedded modes, and CRC32 checksum. Mode records are decoded out of the `reserved` area.
- Dependencies/integration: Uses SMBus block reads, CRC32 verification, a `power` regulator, enable GPIO, and DT backlight binding. Connector bus format/flags are populated directly from EEPROM fields.
- Risks: Trust boundary is the EEPROM content; malformed but checksum-valid payloads can still describe odd timings. The code caps `num_modes` to 4 but otherwise treats EEPROM data as authoritative.
- Study notes: `probe()` performs all EEPROM validation before acquiring panel resources. `get_modes()` reconstructs DRM modes field-by-field instead of using a static mode table, making this driver data-driven rather than hard-coded.
