# Research: sources/bpf-next/drivers/hid/hid-magicmouse.c

Source group: `group-001862-f5896c2a4a96`
Grouped report: `Docs/researches/groups/group-001862-f5896c2a4a96_research.md`

## `sources/bpf-next/drivers/hid/hid-magicmouse.c`

- Purpose: adds multitouch, button emulation, scroll-wheel emulation, and battery handling for Apple Magic Mouse / Magic Trackpad variants over Bluetooth and USB.
- Important symbols:
  - Module params control behavior: `emulate_3button`, `emulate_scroll_wheel`, `scroll_speed`, `scroll_acceleration`, `report_undeciphered`.
  - `struct magicmouse_sc` tracks multitouch state, per-touch scroll state, work for multitouch-enable retry, and a battery polling timer.
  - `magicmouse_emit_touch()` decodes product-specific touch frame layouts and emits MT slot events; for mice it also derives emulated scroll wheel events.
  - `magicmouse_emit_buttons()` uses touch position/size heuristics to emulate middle/right button behavior.
- Dependencies/configuration:
  - Depends on HID raw events, input multitouch APIs, delayed work, timers, and optional `CONFIG_HID_BATTERY_STRENGTH`.
  - Uses product/version-specific constants for geometry, resolutions, report IDs, and feature reports that enable multitouch mode.
- Integration role:
  - `magicmouse_probe()` parses the HID device, starts hardware, optionally schedules USB battery polling, registers synthetic input reports, and sends feature reports to switch the device into multitouch mode.
  - `magicmouse_raw_event()` handles all custom touch report parsing and suppresses/defaults HID input handling as needed.
  - `magicmouse_report_fixup()` rewrites the USB battery descriptor for Magic Mouse 2 / Trackpad 2 so it looks like a mouse collection instead of vendor-defined usage.
- Risks:
  - Parsing is highly device-specific, using many fixed offsets and report-size formulas.
  - Scroll/button emulation is heuristic and user-tunable; behavior can vary with touch size/placement and timing.
  - Multitouch enabling is explicitly hacky for some devices (`-EIO` treated as quasi-success, delayed retry path).
  - Battery polling exists only for certain USB models and depends on separate HID battery infrastructure.
- Study notes:
  - The driver primarily replaces default hid-input behavior with raw packet parsing.
  - Mouse vs trackpad vs Trackpad 2 formats differ materially; most logic branches on `input->id.product`.
  - The recursive `DOUBLE_REPORT_ID` handling is specific to older trackpads sending two reports in one packet.
