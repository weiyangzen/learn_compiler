# Research: sources/bpf-next/drivers/hid/hid-elan.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-elan.c`
- Purpose / integration: custom multitouch driver for selected ELAN touchpads, replacing generic HID input parsing with vendor report decoding and optional mute LED control.
- Important symbols / dependencies: report IDs `0x81/0x82/0x83/0x5d` drive USB/I2C parsing; `elan_get_device_params()` queries max coordinates and resolution via feature reports; `elan_input_configured()` allocates/registers its own MT input device; `elan_start_multitouch()` switches firmware out of mouse emulation; depends on HID raw requests, input MT, LEDs, and USB interface filtering.
- Risks: USB multitouch depends on receiving `ELAN_MT_FIRST_FINGER` followed by `ELAN_MT_SECOND_FINGER`; unexpected ordering drops the gesture; USB devices are accepted only on interface 1; feature-report protocol is fully vendor-specific and fixed-size.
- Study notes: start with `is_not_elan_touchpad()` because many hooks early-exit through it; then read the packet layout comments before the USB/I2C decode helpers.
