# Research: sources/bpf-next/include/drm/bridge/mhl.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/mhl.h`
- Purpose: protocol constant/structure header for MHL/MHL3 control, capabilities, MSC messages, burst payloads, and MHL3 infoframe metadata.
- Important symbols: dense register-offset enums/macros for device capabilities/status/interrupts (`MHL_DCAP_*`, `MHL_DST_*`, `MHL_XDS_*`, `MHL_INT_*`), command/message enums (`MHL_*`, `MHL_MSC_MSG_*`), burst IDs, and packed payload structs such as `mhl3_burst_header`, `mhl_burst_bits_per_pixel_fmt`, and `mhl3_infoframe`.
- Dependencies/integration: only requires Linux integer/endian types, so it is designed as a shared protocol description consumed by bridge, HDMI, or CBUS code.
- Risks: this is effectively wire-format ABI. Many fields are packed and endian-annotated; misuse of `__be16`/`__le16`, checksum handling, or bitmask interpretation will break interoperability. Several enums rely on sequential values matching register offsets.
- Study notes: separate the file mentally into four layers: capabilities/status registers, MSC transaction opcodes, burst payload formats, and MHL3 video/infoframe metadata.
