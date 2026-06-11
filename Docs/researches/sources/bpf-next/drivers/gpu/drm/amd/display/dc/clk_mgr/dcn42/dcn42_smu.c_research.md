# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.c

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.c`
- Purpose: DCN4.2 PMFW mailbox transport and clock-control wrapper layer.
- Important symbols/configuration:
  - Mailbox register aliases: `DAL_MSG_REG`, `DAL_RESP_REG`, `DAL_ARG_REG` mapped onto `MP1_SMN_C2PMSG_71/72/73`.
  - `DALSMC_MSG_*` IDs cover PMFW version, `dispclk`, `dppclk`, hard-min DCFCLK, deep-sleep DCFCLK, PME restore, DPM/WM table transfer, idle optimization, `dprefclk`, `dtbclk`, Z-state control, DTB enable, IPS2 exit/query.
  - `dcn42_smu_wait_for_response()` treats `DALSMC_Result_CmdRejectedBusy` as the busy sentinel.
  - `dcn42_smu_send_msg_with_param()` is the central transaction helper and returns the post-command `DAL_ARG_REG` contents.
- Dependencies: `core_types.h`, `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, `dcn42_smu.h`, MP15 register headers, logger types.
- Integration role: firmware-facing backend for `dcn42_clk_mgr.c`; all SMU clock programming and table transfer flows pass through this file.
- Risks:
  - The response protocol differs from DCN401: this code clears the response register by writing the busy code, so mixing helpers across generations would break.
  - Several message IDs are defined but not wrapped or used in the visible clock-manager code.
  - `union dcn42_dpia_host_router_bw` is unused here.
  - The header declares a TMDP-refclk helper that is not implemented in this visible file.
- Study notes: this file is structurally closer to `dcn35_smu.c` than to the DALSMC transport used by DCN401.
