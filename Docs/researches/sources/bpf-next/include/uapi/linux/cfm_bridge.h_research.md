# Research: sources/bpf-next/include/uapi/linux/cfm_bridge.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cfm_bridge.h`
Purpose: compact UAPI definitions for bridge-side Connectivity Fault Management framing and metadata. Important symbols: fixed protocol lengths and offsets (`CFM_CCM_*`, `ETHER_HEADER_LENGTH`), `struct br_cfm_common_hdr`, and enums for opcodes, MEP domain/direction, and CCM intervals. Dependencies/integration: includes `linux/types.h` and `linux/if_ether.h`; intended for code that builds/parses CFM CCM frames in bridge or test tooling. Risks/study notes: most of the ABI is raw constants rather than helper APIs, so offset mistakes are easy; enum values appear wire/protocol facing and should not be reordered.
