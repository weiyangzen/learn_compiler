# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/dcn301_smu.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/dcn301_smu.c`
VanGogh SMU mailbox implementation using MP1 registers rather than DAL-SMC. It exports helpers for SMU version, DISP/DPREF/DPP/DCF clocks, deep-sleep DCF, display idle optimization, PME workaround, DRAM address setup, and DPM/WM table transfers; `dcn301_smu_send_msg_with_param()` performs polling and timeout logging through `dm_helpers_smu_timeout`. Integration is shared with `vg_clk_mgr.c`; risk is loose error propagation and partially undefined firmware-side semantics for idle optimization bits.
