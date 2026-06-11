# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr_smu_msg.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr_smu_msg.c`
Dedicated DAL-SMC wrapper for `DALSMC_MSG_SmartAccess`. It duplicates the wait/send mailbox pattern from the main DCN30 SMU transport, then exposes `dcn30m_smu_set_smart_mux_switch()` returning the SMU response. Risk is code duplication: transport fixes in `dcn30_clk_mgr_smu_msg.c` must be mirrored here manually.
