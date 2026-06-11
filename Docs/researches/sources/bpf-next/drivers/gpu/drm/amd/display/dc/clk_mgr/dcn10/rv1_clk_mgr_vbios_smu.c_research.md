# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr_vbios_smu.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr_vbios_smu.c`
Low-level RV1 SMU mailbox path for programming `dispclk`. `rv1_smu_wait_for_response()` polls MP1 response register `C2PMSG_91`, `rv1_vbios_smu_send_msg_with_param()` writes parameter/message registers `83/67`, and `rv1_vbios_smu_set_dispclk()` converts kHz to MHz, returns the actual programmed rate, and updates DMCU PSR wait-loop timing if needed. Dependencies are `reg_helper`, `clk_mgr_internal`, DMCU hooks, and hardcoded MP1 register offsets; main risk is minimal recovery beyond `ASSERT(result == OK)`.
