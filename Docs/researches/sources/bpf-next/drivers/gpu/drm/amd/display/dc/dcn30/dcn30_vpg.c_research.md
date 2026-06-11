# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_vpg.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_vpg.c`
- Purpose: DCN3.0 VPG implementation for programming generic secondary/info packets into VPG hardware and selecting immediate vs frame-synchronous update paths.
- Important symbols: `vpg3_update_generic_info_packet()` validates `packet_index <= 14`, waits on `VPG_GENERIC_CONFLICT_OCCURED`, clears conflict, writes header plus 8 payload dwords, then sets one of `VPG_GENERIC{0..14}_{IMMEDIATE,FRAME}_UPDATE`. `vpg3_construct()` wires base context, instance, function table, and register/mask tables.
- Dependencies/integration: Uses `struct vpg`, `struct dc_info_packet`, `reg_helper.h` macros, and the register/mask layout declared in `dcn30_vpg.h`; exported through `dcn30_vpg_funcs`.
- Risks/study notes: The large switch tables are repetitive and easy to desync with header definitions. The code assumes the payload can be treated as `uint32_t[8]`. Conflict handling is polling-based with fixed retry count and TODO comments around proper lock handling.
