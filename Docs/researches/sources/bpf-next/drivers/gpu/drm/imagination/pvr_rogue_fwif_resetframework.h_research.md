# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_resetframework.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_resetframework.h`
- Purpose: defines a minimal FW reset-framework command/register payload, focused on CDM restart state.
- Important symbols: `struct rogue_fwif_rf_registers` with mutually exclusive CDM base fields plus queue/cursor registers, `struct rogue_fwif_rf_cmd`, and `ROGUE_FWIF_RF_CMD_SIZE`.
- Dependencies/integration: includes `pvr_rogue_fwif_shared.h`; likely referenced via `rf_cmd_addr` in `rogue_fwif_fwcommoncontext`.
- Risks/study notes: comment “THIS MUST BE THE LAST MEMBER” signals the struct may be copied/sized dynamically. The union between `cdm_cb_base` and `cdm_ctrl_stream_base` suggests feature-dependent encoding.
