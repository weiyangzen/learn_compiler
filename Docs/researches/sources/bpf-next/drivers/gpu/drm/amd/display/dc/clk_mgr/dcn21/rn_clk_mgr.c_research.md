# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr.c`
Renoir/DCN2.1 clock manager with APU-specific power and watermark handling. Key pieces are `rn_get_active_display_cnt_wa()` for the HDMI/TMDS display-off workaround, `rn_update_clocks()` for low-power vs mission-mode transitions and SMU programming of DCF/DPP/DISP/PHY clocks, `rn_update_clocks_update_dpp_dto()` which uses actual DPP instances from the resource pool, and `build_watermark_ranges()`/`rn_notify_wm_ranges()` that translate bandwidth tables into SMU watermark range sets. Constructor logic selects watermark tables by memory type/platform variant, reads SMU version and retraining capability, populates BW params from SMU DPM tables when available, and enables 48 MHz TMDS refclk powerdown on newer firmware; risks are workaround-heavy branching, zero-clock clamping that can hide upstream bugs, and strong dependence on SMU firmware behavior.
