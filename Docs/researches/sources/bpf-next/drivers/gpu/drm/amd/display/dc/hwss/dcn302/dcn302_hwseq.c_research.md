# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_hwseq.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_hwseq.c`
- Purpose: implements DCN3.02-specific power-gating control for DPP, HUBP, and DSC blocks using per-domain registers.
- Important symbols: `dcn302_dpp_pg_control()`, `dcn302_hubp_pg_control()`, and `dcn302_dsc_pg_control()` map instance numbers to `DOMAIN*_PG_CONFIG/STATUS` registers, set `POWER_GATE`, and poll `PGFSM_PWR_STATUS`.
- Dependencies/integration: depends on register helpers/macros, `struct dce_hwseq`, and `dc->debug` power-gating disable flags. DSC path temporarily enables `DC_IP_REQUEST_CNTL.IP_REQUEST_EN`.
- Risks: invalid instance IDs hit `BREAK_TO_DEBUGGER()`. Gating is skipped if the relevant register reads as zero, implying platform-dependent register presence. DSC flow must restore IP request enable state correctly.
- Study notes: this is a clean example of generation-specific register-level specialization layered on top of a reused higher-level hwseq.
