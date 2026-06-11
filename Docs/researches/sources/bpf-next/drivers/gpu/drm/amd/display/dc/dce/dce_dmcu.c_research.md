# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.c`
- Purpose: DMCU microcontroller control for DCE/DCN: IRAM loading, PSR command transport, DMCU init/version queries, optional PHY lock/unlock, EDID CEA forwarding, and secure-display CRC notifications.
- Important symbols/config: command IDs like `PSR_ENABLE`, `MCP_INIT_DMCU`, `MCP_SEND_EDID_CEA`; function tables `dce_funcs`, `dcn10_funcs`, `dcn20_funcs`, `dcn21_funcs`; helpers such as `dcn10_dmcu_init`, `dcn10_dmcu_setup_psr`, `dcn20_lock_phy`, `dcn10_recv_amd_vsdb`.
- Integration role / risks / study notes: it mediates host-to-microcontroller mailbox traffic for PSR/backlight/EDID sideband features; visible risks are many magic offsets/command numbers, long polling loops around `MASTER_COMM_INTERRUPT`, and behavior branches gated by `dmcu_state`/`auto_load_dmcu`/PSP scratch values that are easy to regress.
