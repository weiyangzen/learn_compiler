# Research: sources/bpf-next/drivers/hid/hid-led.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-led.c`
- Purpose: generic multi-device USB RGB LED driver that exposes supported HID LED gadgets as Linux LED class devices.
- Important symbols: `enum hidled_type/report_type`; per-device `hidled_config` table; transport helpers `hidled_send()`/`hidled_recv()`; device-specific init/write paths for Riso Kagaku, Dream Cheeky, ThingM, Delcom, and Luxafor; `hidled_probe()` selects config by `id->driver_data`, initializes the device, starts HIDRAW-only access, then registers RGB LED class devices.
- Dependencies: HID core raw/output reports, `hidraw`, LED subsystem including multichannel naming conventions, per-device protocol packets, mutex for report serialization.
- Integration role: bypasses normal input semantics and treats selected HID devices as LED controllers exposed under `/sys/class/leds`.
- Risks: protocol support is hand-coded and device-specific; `thingm_init()` mutates `ldev->config` based on firmware response; Delcom probing depends on shared VID/PID family-code disambiguation; I/O uses fixed report sizes and may fail silently on firmware variation.
- Study notes: each RGB group is represented as three separate `led_classdev`s, not a multicolor classdev.
