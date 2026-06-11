# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_clk_mgr.c`
DCN3.1/Yellow Carp clock manager with added z-state and DTBCLK policy. `dcn31_update_clocks()` toggles z-state support and DTBCLK through SMU, manages low-power display-idle optimization with S0i2 readiness, updates DCF/DPP/DISP clocks, wraps `dispclk` changes with `dcn31_disable_otg_wa()`, reuses DCN20 DTO helpers, and finally notifies DMCUB of the new clock set. Constructor allocates framebuffer watermark/DPM buffers, reads SMU version/VCO, chooses DDR5/LPDDR5 watermark tables, optionally fetches and logs SMU DPM tables when `pstate_enabled`, and populates BW params; risks are workaround-heavy live-pipe manipulation and potential display-count overcounting from combined stream/link scans.
