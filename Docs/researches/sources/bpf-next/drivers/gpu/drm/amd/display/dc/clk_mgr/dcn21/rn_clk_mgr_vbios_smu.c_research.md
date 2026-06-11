# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr_vbios_smu.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr_vbios_smu.c`
Renoir SMU mailbox implementation. `rn_vbios_smu_send_msg_with_param()` handles the MP1 register protocol with timeout reporting through `dm_helpers_smu_timeout`, and the exported helpers wrap firmware commands for SMU version, DISP/DPP/DCF/PHY clock control, display-count based power state, 48 MHz TMDS refclk powerdown, PME workaround, and periodic retraining capability. Important risk points are hardcoded message IDs/version gates, negative return values on busy/failure that callers may not fully validate, and assertions that PMFW returns clocks not below the request.
