# Research: sources/bpf-next/drivers/hwmon/pmbus/xdpe1a2g7b.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/xdpe1a2g7b.c`
- Purpose: PMBus driver for Infineon XDPE1A2G5B/XDPE1A2G7B controllers with shared VOUT mode across both pages.
- Important symbols: `xdpe1a2g7b_identify()` reads `PMBUS_VOUT_MODE` on page 0 and selects either linear VOUT or VID mode; only NVIDIA 1.95 mV VID (`XDPE1A2G7B_NVIDIA_195MV`) is accepted.
- Dependencies/config: PMBus core and I2C/OF match tables.
- Integration role: static `pmbus_driver_info` provides two-page capability flags, while `identify` fills voltage-output format and VRM version before core registration.
- Risks/study notes: the code explicitly assumes page configuration is shared and not independently programmable; unsupported VID code types hard-fail probe; page 1 lacks temperature flags compared with page 0.
