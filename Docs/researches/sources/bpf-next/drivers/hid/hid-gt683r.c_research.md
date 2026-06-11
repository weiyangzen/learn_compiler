# Research: sources/bpf-next/drivers/hid/hid-gt683r.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-gt683r.c`
Purpose: HID-driven LED controller for MSI GT683R laptop lighting panels.

- Important symbols/config: three panel slots (`back`, `side`, `front`), `enum gt683r_led_mode`, sysfs `mode` attribute under each LED classdev group.
- Dependencies: HID raw feature reports, LED class, workqueue, per-device mutex.
- Integration role: `gt683r_led_probe()` starts HID in `HID_CONNECT_HIDRAW` mode, registers three LED class devices, and defers hardware programming to `gt683r_led_work()`. The work item computes enabled panel bitmask and mode, then sends feature reports via `gt683r_leds_set()` and `gt683r_mode_set()`.
- Risks: per-update allocations for fixed 8-byte buffers are inefficient; `brightness_set` is async and does not report hardware failures to callers; sysfs `mode` is shared state duplicated under every LED device group.
- Study notes: good example of a HID driver that mostly exists to expose LEDs/sysfs, not input.
