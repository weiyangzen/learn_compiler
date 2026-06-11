# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/acx.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/acx.h`
Primary common ACX ABI header: interrupt bits, generic ACX header, role/PS enums, dozens of packed command/interrogate payloads, filter/rate/HT/BA structs, configuration constants, and ACX ID assignments. It is the core schema layer shared across wlcore and chip-family extensions. Important integration points are `struct acx_header`, host-interface bitmap flags, HT capability bit `WL12XX_HT_CAP_HT_OPERATION`, and the large enum of ACX command IDs. Risk/study note: because both common and family-specific code extend this interface, changes here have wide blast radius across boot, runtime config, and debug tooling.
