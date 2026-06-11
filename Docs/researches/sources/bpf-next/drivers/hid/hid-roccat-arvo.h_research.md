# Research: sources/bpf-next/drivers/hid/hid-roccat-arvo.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-arvo.h`
Purpose: local wire-format and device-state definitions for the Arvo driver. It documents command IDs, fixed-size feature payloads, special event encoding, and the in-memory `arvo_device`.

Important symbols/configuration: packed structs include `arvo_mode_key`, `arvo_key_mask`, `arvo_actual_profile`, `arvo_special_report`, and `arvo_roccat_report`; command enum values (`0x3`-`0x7`) are consumed by sysfs I/O paths in `hid-roccat-arvo.c`. `struct arvo_device` stores lock, current profile, and Roccat char-device state.

Integration role and risks: ABI relevance is high because userspace sysfs binaries and USB control payloads depend on these exact sizes and field orders. Risk is limited inline validation: many fields are still named `unknown`, so external semantics are partially opaque.

Study notes: this header is effectively the device protocol map for Arvo.
