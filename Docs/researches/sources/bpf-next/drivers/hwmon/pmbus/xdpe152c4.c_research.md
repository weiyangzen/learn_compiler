# Research: sources/bpf-next/drivers/hwmon/pmbus/xdpe152c4.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/xdpe152c4.c`
- Purpose: Minimal PMBus descriptor driver for Infineon XDPE152-family VR controllers.
- Important symbols: static `xdpe152_info` declares two pages, linear formats, and asymmetric capabilities between page 0 and page 1 (`TEMP/TEMP2` only on page 0).
- Dependencies/config: PMBus core plus I2C/OF match tables.
- Integration role: probe simply duplicates the static descriptor and hands it to `pmbus_do_probe()`.
- Risks/study notes: there is no runtime identification or calibration; correctness relies entirely on the hardcoded capability map being valid for both supported IDs.
