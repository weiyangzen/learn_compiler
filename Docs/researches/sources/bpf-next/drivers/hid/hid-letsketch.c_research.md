# Research: sources/bpf-next/drivers/hid/hid-letsketch.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-letsketch.c`
- Purpose: replaces the tablet’s default partial/incorrect generic HID behavior with a raw-mode driver for the LetSketch/VSON WP9620N, exposing full tablet coordinates, pressure, stylus buttons, and a separate pad device.
- Important symbols/config: `struct letsketch_data` holds the two synthetic `input_dev`s and an in-range timeout timer; `letsketch_probe()` performs the device-specific “magic handshake” by reading USB string descriptors; `letsketch_raw_event()` decodes 12-byte raw reports into pen or pad events.
- Dependencies: USB-only (`hid_is_usb()`), USB string-descriptor IO (`usb_string()`), HID core, input core, timer API, and `get_unaligned_le16()` for report decoding.
- Integration role: binds only to USB interface 0, switches the hardware into raw mode before `hid_parse()`/`hid_hw_start(HID_CONNECT_HIDRAW)`, then registers custom input devices instead of relying on the tablet’s other HID interfaces.
- Risks: the raw-mode enable sequence is firmware-sensitive and timing-dependent; no explicit remove callback is visible even though a timer is armed, so teardown behavior depends on generic HID/input lifetime guarantees outside this file; unknown-header warnings print `raw_data[0]` even though dispatch keys on `raw_data[1] & 0xf0`.
- Study notes: the key design point is that this driver bypasses the device’s “normal” interfaces rather than enhancing them. Interface selection and the string-descriptor handshake are the unusual parts to remember.
