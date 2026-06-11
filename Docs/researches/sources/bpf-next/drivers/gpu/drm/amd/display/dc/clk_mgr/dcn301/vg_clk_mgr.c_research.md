# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/vg_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/vg_clk_mgr.c`
VanGogh clock manager. `vg_update_clocks()` controls low-power display-idle optimization, DCF/deep-sleep minima, DPP/DISP clock ordering, and DTO updates; the file also contains boot register dump helpers, watermark-range construction/notification, SMU DPM-table fetch into framebuffer memory, and `vg_clk_mgr_helper_populate_bw_params()` which derives BW tables from SMU clocks plus BIOS memory info. Constructor logic allocates framebuffer-backed watermark and DPM buffers with dummy fallbacks, reads SMU version/VCO, chooses DDR4 vs LPDDR5 watermark tables, records boot snapshot, populates BW params, and frees temporary DPM memory; risks are dummy-table fallback masking failures and subtle watermark-field semantics that deserve cross-checking.
