# Research: sources/bpf-next/drivers/input/rmi4/rmi_f1a.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f1a.c`
- Purpose: RMI Function 1A button driver driven by firmware/device properties.
- Important symbols: `struct f1a_data` stores the shared input device plus a dynamically loaded keymap; `rmi_f1a_parse_device_properties()` reads `linux,keycodes`; `rmi_f1a_attention()` reads a one-byte button bitmask and reports keys.
- Dependencies: generic firmware property API (`device_property_*`), shared input device from `rmi_driver_data`, core RMI block reads.
- Integration role: optional button-function handler that adds capabilities to the already-created RMI input device when platform firmware supplies the mapping.
- Risks: only a single byte of button state is read, so visible code supports at most 8 buttons; no `input_sync()` is issued here, so synchronization behavior depends on surrounding input stack usage.
- Study notes: this driver is intentionally minimal; almost all behavior is platform-data driven.
