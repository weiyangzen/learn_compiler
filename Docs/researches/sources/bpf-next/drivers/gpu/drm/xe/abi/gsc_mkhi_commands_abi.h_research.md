# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_mkhi_commands_abi.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_mkhi_commands_abi.h`
- Purpose: ABI definitions for MKHI-over-GSC messages, specifically the graphics service compatibility-version query.
- Important symbols: `HECI_MEADDRESS_MKHI`, `struct gsc_mkhi_header`, `MKHI_GROUP_ID_GFX_SRV`, `MKHI_GFX_SRV_GET_HOST_COMPATIBILITY_VERSION`, `gsc_get_compatibility_version_in/out`.
- Dependencies/integration: plain UAPI-like firmware ABI structs layered under the generic GSC header.
- Risks/study notes: very narrow command coverage in this file; result handling depends on `gsc_mkhi_header.result` and the returned version tuple fields.
