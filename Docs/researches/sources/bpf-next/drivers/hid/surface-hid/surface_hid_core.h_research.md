# Research: sources/bpf-next/drivers/hid/surface-hid/surface_hid_core.h

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/surface-hid/surface_hid_core.h`
Purpose: shared type/ABI header for Surface SSAM HID transports.

Important symbols/configuration: descriptor entry enum, packed `struct surface_hid_descriptor`, packed `struct surface_hid_attributes`, ops vtable `struct surface_hid_device_ops`, runtime object `struct surface_hid_device`, and exported core APIs/PM ops.

Dependencies: generic HID, PM, SSAM controller/device types.

Integration role: formalizes the split between transport-specific command/event logic and common HID registration logic.

Risks: descriptor structs are packed and size-asserted, so firmware protocol changes would require explicit structure updates. `_unknown[22]` in `surface_hid_attributes` documents incomplete protocol knowledge.

Study notes: the core expects exactly one report descriptor and a 32-byte attributes block; those invariants are enforced in code.
