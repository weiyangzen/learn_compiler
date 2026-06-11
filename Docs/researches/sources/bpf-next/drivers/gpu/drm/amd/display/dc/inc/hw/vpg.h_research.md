# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/vpg.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/vpg.h`
- Purpose: small abstraction for Video Packet Generator control.
- Important symbols: opaque `vpg`, `vpg_funcs` with generic info-packet update and power on/off, and `vpg` context struct.
- Dependencies/integration: depends on `dc_context` and `dc_info_packet`; stream encoder structs hold `vpg *`.
- Risks/study notes: packet update API is generic by packet index and immediate-update flag, so packet numbering conventions live elsewhere and must stay aligned.
