# Research: sources/bpf-next/drivers/hwmon/abituguru3.c

Source group: `group-001878-ed3e7d1a74c8`
Grouped report: `Docs/researches/groups/group-001878-ed3e7d1a74c8_research.md`

## `sources/bpf-next/drivers/hwmon/abituguru3.c`
- Purpose: hwmon platform driver for uGuru revision 3 chips on newer Abit boards; this version is read-only for sensor values/settings.
- Important symbols/config: uGuru3 protocol/bank constants (`SETTINGS_BANK`, `SENSORS_BANK`, `MISC_BANK`, `BOARD_ID`), status bits, `ABIT_UGURU3_WAIT_TIMEOUT`, and a large static motherboard table mapping board IDs/DMI names to sensor labels, ports, types, and conversion factors.
- Core logic: protocol synchronization via `abituguru3_synchronize`; generic reads through `abituguru3_read` and `abituguru3_read_increment_offset`; cache refresh in `abituguru3_update_device`; probe reads motherboard ID, matches sensor table, then dynamically creates per-sensor sysfs files (`in/temp/fan` plus labels and alarm/mask state).
- Dependencies/integration: raw ISA port I/O, DMI probing with fallback manual detection, platform driver/device registration, simple PM suspend/resume locking, hwmon registration after per-board sensor map selection.
- Risks/study notes: support quality depends heavily on the static board table and DMI aliases; unknown board IDs fail probe; comments note DMI matching is incomplete and manual detection is temporary; settings are exposed read-only even when decoded, reflecting conservative hardware handling.
