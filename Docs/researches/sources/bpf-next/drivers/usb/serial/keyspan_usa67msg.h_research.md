# Research: sources/bpf-next/drivers/usb/serial/keyspan_usa67msg.h

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/keyspan_usa67msg.h`

- Purpose: protocol definition for the USA28XG/USA67-style message format, another variant of the Keyspan control/status ABI.
- Important symbols/configuration: typedef’d structs `keyspan_usa67_portControlMessage`, `keyspan_usa67_portStatusMessage`, and matching global control/status/debug structs. Bit definitions mostly mirror USA26-style semantics.
- Integration role: `keyspan_usa67_send_setup()` fills the control struct, `usa67_instat_callback()` parses the status struct, and `msg_usa67` entries in `keyspan_callbacks[]` reuse USA26-style data callback behavior.
- Dependencies: consumed only through `keyspan.c`; model-specific selection happens via `usa28xg_device_details`.
- Risks: reuse of USA26 data callbacks with USA67 status/control structs suggests the family is partly hybridized in code; any protocol drift between headers and firmware would be easy to miss. Comments remain the main source for packet semantics.
- Study notes: useful for understanding how the driver reuses common data-path code while swapping control/status wire formats.
