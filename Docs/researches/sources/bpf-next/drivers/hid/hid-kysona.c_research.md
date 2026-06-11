# Research: sources/bpf-next/drivers/hid/hid-kysona.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-kysona.c`
- Purpose: HID driver for Kysona/VXE mice that exposes battery/charging status through the power-supply subsystem by polling proprietary reports.
- Important symbols: `struct kysona_drvdata` stores online/battery state and delayed work; `kysona_online_request[]` and `kysona_battery_request[]` are fixed outbound report payloads; `kysona_battery_probe()` registers a battery and starts periodic polling; `kysona_raw_event()` decodes returned reports into `online`, `battery_capacity`, `battery_charging`, and `battery_voltage`.
- Dependencies: USB-only HID devices, power-supply subsystem, raw HID output reports, delayed work.
- Integration role: augments otherwise generic mouse handling with battery telemetry on interface `1`; normal HID input still comes from `hid_hw_start(HID_CONNECT_DEFAULT)`.
- Risks: protocol is fully magic-byte based; polling is periodic rather than event-driven; `kysona_probe()` logs `ret` from the wrong variable on battery-probe failure; only exact packet sizes/IDs are accepted.
- Study notes: status is updated asynchronously via `raw_event`; sysfs battery reads only reflect the last polled response.
