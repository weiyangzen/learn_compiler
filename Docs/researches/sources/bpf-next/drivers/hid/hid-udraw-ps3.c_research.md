# Research: sources/bpf-next/drivers/hid/hid-udraw-ps3.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-udraw-ps3.c`
Purpose: custom multi-input driver for the THQ PS3 uDraw tablet, splitting one HID stream into separate joypad, touchpad, pen, and accelerometer input devices.

Important symbols/configuration: `struct udraw` stores four `input_dev`s plus state for unreliable two-finger tracking; `udraw_raw_event()` decodes a fixed 27-byte packet into joypad buttons/D-pad, pen/touch coordinates, pen pressure, and accel axes; helper setup functions configure each synthetic input device with axis/key ranges and properties; probe allocates/registers the devices, then starts HID with `HID_CONNECT_HIDRAW | HID_CONNECT_DRIVER`.

Dependencies/integration: bypasses generic HID input mapping almost entirely by reporting directly to `input_dev`s from `raw_event`; open/close handlers bridge each synthetic input node to `hid_hw_open/close`.

Risks: packet layout is entirely hardcoded; `clamp_accel()` arithmetic appears suspicious because it divides by `(range * 0xFF)`, likely collapsing values heavily; `ret = input_register_device(...) || ...` converts failures to boolean `1` rather than the real errno. Study notes: good case study in building multiple higher-level Linux input devices from one opaque vendor HID stream.
