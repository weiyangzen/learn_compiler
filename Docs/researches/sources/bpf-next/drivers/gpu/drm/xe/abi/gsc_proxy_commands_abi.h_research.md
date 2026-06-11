# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_proxy_commands_abi.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_proxy_commands_abi.h`
- Purpose: ABI for GSC proxy messaging, including header format, address constants, and proxy message types.
- Important symbols: `HECI_MEADDRESS_PROXY`, `struct xe_gsc_proxy_header`, `GSC_PROXY_TYPE`, `GSC_PROXY_PAYLOAD_LENGTH`, `GSC_PROXY_ADDRESSING_*`, `enum xe_gsc_proxy_type`.
- Dependencies/integration: firmware transport contract for KMD/GSC/CSME proxy exchanges.
- Risks/study notes: the header packs message type and payload length into one `u32`, so field extraction must use masks correctly; addressing values are opaque ABI constants, not derived enums.
