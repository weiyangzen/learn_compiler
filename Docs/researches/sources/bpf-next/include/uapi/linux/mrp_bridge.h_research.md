# Research: sources/bpf-next/include/uapi/linux/mrp_bridge.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mrp_bridge.h`
- Purpose: Basic UAPI enums and constants for bridge Media Redundancy Protocol.
- Important symbols/deps: Frame sizing/version constants plus enums for ring roles/states, interconnect roles/states, port roles/states, and TLV/sub-TLV header types.
- Integration/risk/study notes: This is essentially a protocol vocabulary header; no structs are defined here, so integration happens through other netlink or bridge APIs that consume these enums.
