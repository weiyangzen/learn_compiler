# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_pxp_commands_abi.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_pxp_commands_abi.h`
- Purpose: ABI definitions for PXP-over-GSC commands such as HuC auth, session creation, and stream-key invalidation.
- Important symbols: `HECI_MEADDRESS_PXP`, `PXP_APIVER()`, `PXP_MAX_PACKET_SIZE`, `enum pxp_status`, `struct pxp_cmd_header`, `PXP43_CMDID_*`, `pxp43_*_in/out`.
- Dependencies/integration: depends only on sizes/types headers but encodes firmware protocol contracts used by xe PXP/GSC code.
- Risks/study notes: `pxp_cmd_header` reuses one union field as either input `stream_id` or output `status`; the bitfield comments/macros describe session metadata packed into that same word, so request/response interpretation must stay version-specific.
