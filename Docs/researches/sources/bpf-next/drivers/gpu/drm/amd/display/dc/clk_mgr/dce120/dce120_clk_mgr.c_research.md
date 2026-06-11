# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce120/dce120_clk_mgr.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce120/dce120_clk_mgr.c`
DCE120/121 specialization built on DCE112 behavior. It adds a new max-clock table, changes DP refclk defaults, introduces `dce121_clock_patch_xgmi_ss_info()` to reuse spread-spectrum fields for xGMI/WAFL cases, and updates clocks via `dm_pp_apply_clock_for_voltage_request()` for both display and PHY clocks rather than only a coarse power-state request. Integration-wise this is where AI-family clock policy starts coupling display clocks with xGMI state; risk is that SS adjustment semantics now affect display-clock voltage requests as well, which is correct only if the xGMI workaround assumptions hold.
