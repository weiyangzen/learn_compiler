# Research: sources/bpf-next/drivers/hid/hid-lg-g15.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lg-g15.c`
- Purpose: HID driver for Logitech G-series gaming-key/LCD keyboards and the Z-10 speaker touch keys, handling extra macro keys, menu keys, joystick input on G13, and multiple LED/backlight schemes.
- Important symbols/config: `enum lg_g15_model` drives all model branching; `struct lg_g15_data` stores transfer buffer, LEDs, work item, input devices, and cached hardware state; the `lg_g13_*`, `lg_g15_*`, and `lg_g510_*` groups implement model-specific LED protocols and raw input decoding; `lg_g15_probe()` disables firmware keyboard emulation for G-keys and registers Linux input/LED devices.
- Dependencies: HID/input/USB plus LED class and multicolor LED APIs. Raw HID feature/input/output reports are central, especially for G13/G510 RGB state and G15 brightness/macro LED control.
- Integration role: registered as `lg-g15`; it often uses `HID_CONNECT_HIDRAW` and custom raw-event decoding instead of generic hid-input, except G510 models that keep `HID_CONNECT_HIDINPUT`. It translates proprietary report formats into standard `KEY_MACRO*`, `KEY_KBD_LCD_MENU*`, mute, and joystick events.
- Risks: very dependent on exact report sizes/IDs and model-specific bit layouts; some “fallback to generic hid-input” logic happens after custom startup/driver-data setup, so recovery depends on HID core behavior; work items are used for hardware-state resync but no explicit remove callback is visible here to cancel them.
- Study notes: treat G13, G15/G15v2, G510, and Z-10 as separate mini-drivers sharing a file. G13 is the most structurally different because it exposes both a macropad and a separate joystick input device.
