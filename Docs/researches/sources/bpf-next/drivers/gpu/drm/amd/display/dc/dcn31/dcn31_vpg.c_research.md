# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_vpg.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_vpg.c`
- Purpose: DCN31 VPG wrapper that reuses DCN30 generic packet programming and adds VPG memory low-power control.
- Important symbols: `dcn31_vpg_funcs` uses `vpg3_update_generic_info_packet` plus `vpg31_poweron()`/`vpg31_powerdown()`. Power control toggles `VPG_MEM_PWR` light-sleep bits and reads `VPG_GSP_MEM_PWR_STATE` on power-on.
- Dependencies/integration: Includes `dcn30/dcn30_vpg.h` for the actual packet update routine and `dc/dc.h` for debug low-power flags.
- Risks/study notes: Power-on logic is conditional both on debug flag and current power state, so callers must not assume a write always occurs. Generic packet behavior is inherited wholesale from DCN30.
