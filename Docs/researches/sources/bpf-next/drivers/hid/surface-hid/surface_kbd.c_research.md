# Research: sources/bpf-next/drivers/hid/surface-hid/surface_kbd.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/surface-hid/surface_kbd.c`
Purpose: legacy Surface keyboard transport over SSAM/platform-device path for Surface Laptop 1/2.

Important symbols/configuration: keyboard-specific command IDs in `enum surface_kbd_cid`, descriptor and feature-report RPC helpers, event filter `ssam_kbd_is_input_event()`, notifier callback `ssam_kbd_event_fn()`, caps-lock LED extraction `skbd_get_caps_led_value()`, and probe/remove.

Dependencies: platform device framework, SSAM controller client binding, shared core from [`surface_hid_core.h`](#), and HID helpers like `hidinput_get_led_field()`/`hid_field_extract()`.

Integration role: another transport backend for `surface_hid_device_add()`, but unlike `surface_hid.c` it binds through ACPI/platform-device and uses a fixed SSAM UID for the integrated keyboard.

Risks: output-report support is intentionally limited to Caps Lock LED updates; other output reports return `-EIO`. Feature-report support assumes a single fixed-size 7-byte report and rejects anything smaller or with mismatched report ID.

Study notes: event filtering manually checks UID fields because registry/device target categories do not align here. That manual matching is essential to understanding why this driver does not use the same notifier setup semantics as `surface_hid.c`.
