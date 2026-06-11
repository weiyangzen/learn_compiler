# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.c`
DCN3.1 SMU mailbox layer. It adds message support for watermark/DPM table transfer, display idle optimization, DTB/DPREF frequency queries, z-state allow/disallow, and DTBCLK enable, while most helpers short-circuit if SMU is absent or `pstate_enabled` is false. `dcn31_smu_send_msg_with_param()` special-cases watermark-transfer failure to log rather than hard-assert, but otherwise uses the familiar poll/write/poll MP1 flow; risk is mixed return conventions and behavior gates controlled by debug flags.
