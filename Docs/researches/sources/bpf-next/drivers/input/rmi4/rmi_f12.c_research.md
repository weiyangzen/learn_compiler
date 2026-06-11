# Research: sources/bpf-next/drivers/input/rmi4/rmi_f12.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f12.c`
- Purpose: RMI Function 12 driver for newer 2D touch sensors using register descriptors instead of the F11-style hardcoded query walk.
- Important symbols: `struct f12_data` tracks register descriptors and offsets for Data1/Data5/Data6/Data9/Data15; `rmi_f12_read_sensor_tuning()` extracts geometry and physical size; `rmi_f12_process_objects()` decodes 8-byte per-object touch records; `rmi_f12_write_control_regs()` toggles dribble in Control20.
- Dependencies: register-descriptor helpers (`rmi_read_register_desc`, `rmi_get_register_desc_item`, `rmi_register_desc_calc_*`), `rmi_2d_sensor` helpers, MT input APIs, platform/OF sensor data.
- Integration role: descriptor-driven successor to F11, mapping F12’s flexible data register layout into the same generic 2D input reporting path.
- Risks: object decoding only maps a subset of defined object types to specific `RMI_2D_OBJECT_*` values; relative data support is detected but not visibly reported here; attention-size logic differs depending on whether transport already supplies HID attention payloads.
- Study notes: the descriptor parsing in probe is the key part to study; it decides both what the device can report and which pieces are expected in attention data.
