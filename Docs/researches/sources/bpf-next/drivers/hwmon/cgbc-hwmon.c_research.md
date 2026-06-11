# Research: sources/bpf-next/drivers/hwmon/cgbc-hwmon.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/cgbc-hwmon.c`
- Purpose: hwmon frontend for a Congatec Board Controller MFD child; it discovers controller-reported sensors dynamically and maps them to temp/in/curr/fan channels.
- Important symbols/config: `cgbc_hwmon_cmd()` wraps board-controller command `0x77`, `cgbc_hwmon_probe_sensors()` parses type/id/active bits from returned metadata, and `cgbc_hwmon_find_sensor()` compensates for the controller not distinguishing current from voltage by offsetting current channels.
- Integration/risk/study notes: depends on parent `cgbc_device_data` and MFD command transport; actual values are fetched on every read with no cache. Risks are fixed hwmon channel tables being larger than the active-discovered set, channel-number translation complexity for current sensors, and sparse validation of returned sensor payloads beyond type/channel bounds.
