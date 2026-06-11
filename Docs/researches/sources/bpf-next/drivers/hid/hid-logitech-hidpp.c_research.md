# Research: sources/bpf-next/drivers/hid/hid-logitech-hidpp.c

Source group: `group-001862-f5896c2a4a96`
Grouped report: `Docs/researches/groups/group-001862-f5896c2a4a96_research.md`

## `sources/bpf-next/drivers/hid/hid-logitech-hidpp.c`

- Purpose: implements Logitech HID++ transport and device features for both receiver-routed devices and direct USB/Bluetooth HID++ devices, covering naming, battery, hi-res scrolling, touchpads, special mouse/keyboards, and force feedback.
- Important symbols:
  - `struct hidpp_device` is the central runtime object: synchronous request state (`send_mutex`, waitqueue, answer buffer), quirks/capabilities, battery state, delayed work, and optional subclass private data.
  - `struct hidpp_report` abstracts both RAP/HID++ 1.0 (`rap`) and FAP/HID++ 2.0 (`fap`) packets.
  - Quirk flags (`HIDPP_QUIRK_*`) drive behavior for device classes (`WTP`, `M560`, `K400`, `G920`) and feature toggles (consumer keys, extra mouse buttons, hi-res scroll, delayed init, etc.).
  - `hidpp_send_message_sync()`, `hidpp_send_fap_command_sync()`, and `hidpp_send_rap_command_sync()` are the core transport helpers.
- Dependencies/configuration:
  - Heavy use of HID core, input subsystem, power supply subsystem, USB wireless status, workqueues, waitqueues, and fixed-point trig for force feedback.
  - Supports three report sizes (`0x10`, `0x11`, `0x12`); `hidpp_validate_device()` verifies descriptor-advertised lengths before enabling HID++ handling.
  - Module param `disable_tap_to_click` affects K400 behavior.
- Integration role:
  - Binds to synthetic DJ children (`HID_GROUP_LOGITECH_DJ_DEVICE` / `27MHZ`) and selected direct USB/Bluetooth devices.
  - `hidpp_probe()` first starts HID without input/hidraw, fetches stable name/serial via HID++, then connects hid-input/hidraw so userspace sees corrected metadata.
  - `hidpp_connect_event()` performs deferred “device is really online now” initialization: subclass setup, battery probing, hi-res scroll detection, optional delayed input creation.
  - `hidpp_raw_event()` handles synchronous command replies, connect/disconnect events, battery notifications, wheel/button/vendor-key side channels, then subclass raw handlers (`wtp_raw_event`, `m560_raw_event`).
- Major feature areas visible here:
  - Battery support spans HID++ 1.0 register reads and several HID++ 2.0 features (`0x1000`, `0x1001`, `0x1004`, `0x1f20`, solar keyboard).
  - Hi-res scrolling supports HID++ 1.0 fast scroll and HID++ 2.0 wheel/scroll features, with `hidpp_scroll_counter` converting hi-res units into legacy wheel events.
  - Touchpad support (`wtp_*`) converts raw HID++ multitouch frames into MT slot events.
  - G920/G923 force feedback uses HID++ feature `0x8123`, a dedicated single-threaded workqueue, and input FF hooks.
- Risks:
  - Return conventions are tricky: positive values are protocol errors, negative values are transport/kernel errors.
  - Large feature surface means many special cases; behavior is driven by device tables plus dynamic feature detection.
  - Force-feedback commands are queued asynchronously; queue growth is only warned about, not bounded.
  - Battery initialization picks one active battery model path; mixed/partial feature support could be brittle.
  - Some parsing uses direct casts/packed layouts and fixed byte offsets, so ABI drift in device firmware would be hard to tolerate.
- Study notes:
  - The file is organized by HID++ feature page and device class; reading it top-down as transport helpers -> feature pages -> subclasses -> generic glue is the easiest path.
  - `hidpp_report_fixup()` and delayed `hid_connect()` are key to understanding how this driver corrects descriptors and exported metadata before userspace sees the device.
  - For receiver-backed devices, this file is downstream of `hid-logitech-dj.c`; for direct USB/Bluetooth devices, it is the primary functional driver.
