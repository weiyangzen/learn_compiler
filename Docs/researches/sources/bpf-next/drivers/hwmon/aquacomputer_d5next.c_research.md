# Research: sources/bpf-next/drivers/hwmon/aquacomputer_d5next.c

Source group: `group-001880-d718994f92b1`
Grouped report: `Docs/researches/groups/group-001880-d718994f92b1_research.md`

## `sources/bpf-next/drivers/hwmon/aquacomputer_d5next.c`
- Purpose: multi-device HID `hwmon` driver for Aquacomputer products, handling both report-driven devices and legacy feature-report devices.
- Important symbols: `enum kinds`, the large offset/label tables, and `struct aqc_data`, which parameterizes each product’s report layout, control-report format, sensor counts, labels, and checksum handling.
- Data paths: normal devices update sensor caches in `aqc_raw_event()` from incoming HID report `0x01`; legacy devices (`aquastreamxt`, `poweradjust3`, `highflow`) are polled via `aqc_legacy_read()`. Writable controls use feature reports through `aqc_get_ctrl_data()` / `aqc_send_ctrl_data()`.
- Integration role: `aqc_probe()` selects the per-product layout from USB product ID, filters special composite HID cases (`aquaero`, `leakshield`), allocates the control buffer, registers hwmon channels dynamically via visibility checks, and exposes serial/firmware/power-cycle info in debugfs.
- Dependencies: HID raw requests, CRC16/USB for control reports on most devices, hwmon read/read_string/write ops, late driver init (`late_initcall`) so the HID stack is ready first.
- Risks/study notes: correctness is table-driven and offset-sensitive; for non-legacy devices, reads return `-ENODATA` until a status report arrives; shared mutable state (`buffer`, cached arrays) has no explicit locking, so concurrent hwmon accesses and raw events rely on benign races.
