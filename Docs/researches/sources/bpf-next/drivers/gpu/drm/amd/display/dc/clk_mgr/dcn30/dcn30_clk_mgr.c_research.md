# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c`
Main DCN3 clock manager for SMU11-style DAL-SMC parts. `dcn3_init_clocks()` probes SMU presence/version, validates driver/message headers, queries DPM levels for DCF/DTB/SOC/DISP/DPP/PHY/UCLK into `bw_params`, and builds watermark ranges; `dcn3_update_clocks()` then drives display count, DCF/deep-sleep/UCLK/P-state policy, sets hard minimums for PP clocks through generic SMU messages, and reuses DCN2 dentist/DTO programming. Constructor setup includes register tables, VCO calculation from PLL registers, GPU-memory allocation for the watermark table, and BW-param allocation; study note is that this file marks the transition to a more generic per-`PPCLK_e` SMU contract, with risk around optional-SMU fallback behavior and TODO-grade boot `dprefclk` discovery.
