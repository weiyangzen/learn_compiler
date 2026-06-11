# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.c

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.c`
- Purpose: DCN4.01 DALSMC mailbox transport and SMU wrapper layer.
- Important symbols/configuration:
  - Mailbox registers are raw MMIO numbers: `mmDAL_MSG_REG`, `mmDAL_ARG_REG`, `mmDAL_RESP_REG`.
  - Core helpers: `dcn401_smu_wait_for_response()`, `dcn401_smu_send_msg_with_param()`, plus delay-accounting variants used for hardmin-status timing.
  - Version checks: `dcn401_smu_get_smu_version()`, `dcn401_smu_check_driver_if_version()`, `dcn401_smu_check_msg_header_version()`.
  - Hardmin plumbing: `dcn401_smu_set_hard_min_by_freq()`, `dcn401_smu_get_hard_min_status()`, `dcn401_smu_wait_hard_min_status()`.
  - DPM discovery: `dcn401_smu_get_dpm_freq_by_index()`, `dcn401_smu_get_dc_mode_max_dpm_freq()`, `dcn401_smu_get_num_of_umc_channels()`.
- Dependencies: `dalsmc.h`, `dcn401_smu14_driver_if.h`, `clk_mgr_internal.h`, `reg_helper.h`, logger/trace macros.
- Integration role: the only layer that knows the DCN401 SMU mailbox register layout and DALSMC encoding; the main clock manager calls these wrappers exclusively.
- Risks:
  - Most functions do not check `smu_present`; they assume the caller already gated access.
  - The transport does not fail fast if the initial “response register ready” wait times out.
  - There is visible unit ambiguity around hardmin responses: comments mention MHz while logs/callers treat returned values as KHz.
  - Temporary `#ifndef` fallbacks for `DALSMC_MSG_SubvpUclkFclk` and `DALSMC_MSG_GetNumUmcChannels` indicate header drift risk.
- Study notes: this protocol uses `0` as the “waiting” response value, unlike DCN35/DCN42 which use explicit busy codes.
